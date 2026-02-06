# ⚡ Project 19: Software Renderer

## Overview
Build a 3D software renderer with rasterization.

## Learning Objectives
- 3D math (vectors, matrices)
- Rasterization pipeline
- Depth buffering
- Texture mapping basics

## Implementation

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <algorithm>
#include <fstream>

// Vector3
struct Vec3 {
    float x, y, z;
    
    Vec3(float x = 0, float y = 0, float z = 0) : x(x), y(y), z(z) {}
    
    Vec3 operator+(const Vec3& v) const { return {x + v.x, y + v.y, z + v.z}; }
    Vec3 operator-(const Vec3& v) const { return {x - v.x, y - v.y, z - v.z}; }
    Vec3 operator*(float s) const { return {x * s, y * s, z * s}; }
    
    float dot(const Vec3& v) const { return x * v.x + y * v.y + z * v.z; }
    Vec3 cross(const Vec3& v) const {
        return {y * v.z - z * v.y, z * v.x - x * v.z, x * v.y - y * v.x};
    }
    
    float length() const { return std::sqrt(dot(*this)); }
    Vec3 normalize() const { float l = length(); return l > 0 ? *this * (1/l) : *this; }
};

// 4x4 Matrix
struct Mat4 {
    float m[4][4] = {{1,0,0,0},{0,1,0,0},{0,0,1,0},{0,0,0,1}};
    
    static Mat4 identity() { return Mat4(); }
    
    static Mat4 translation(float x, float y, float z) {
        Mat4 t;
        t.m[0][3] = x; t.m[1][3] = y; t.m[2][3] = z;
        return t;
    }
    
    static Mat4 scale(float x, float y, float z) {
        Mat4 s;
        s.m[0][0] = x; s.m[1][1] = y; s.m[2][2] = z;
        return s;
    }
    
    static Mat4 rotationY(float angle) {
        Mat4 r;
        float c = std::cos(angle), s = std::sin(angle);
        r.m[0][0] = c;  r.m[0][2] = s;
        r.m[2][0] = -s; r.m[2][2] = c;
        return r;
    }
    
    static Mat4 rotationX(float angle) {
        Mat4 r;
        float c = std::cos(angle), s = std::sin(angle);
        r.m[1][1] = c;  r.m[1][2] = -s;
        r.m[2][1] = s;  r.m[2][2] = c;
        return r;
    }
    
    static Mat4 perspective(float fov, float aspect, float near, float far) {
        Mat4 p;
        float tanHalf = std::tan(fov / 2);
        p.m[0][0] = 1 / (aspect * tanHalf);
        p.m[1][1] = 1 / tanHalf;
        p.m[2][2] = -(far + near) / (far - near);
        p.m[2][3] = -2 * far * near / (far - near);
        p.m[3][2] = -1;
        p.m[3][3] = 0;
        return p;
    }
    
    Mat4 operator*(const Mat4& b) const {
        Mat4 r;
        for (int i = 0; i < 4; i++) {
            for (int j = 0; j < 4; j++) {
                r.m[i][j] = 0;
                for (int k = 0; k < 4; k++) {
                    r.m[i][j] += m[i][k] * b.m[k][j];
                }
            }
        }
        return r;
    }
    
    Vec3 transform(const Vec3& v, float w = 1) const {
        float x = m[0][0]*v.x + m[0][1]*v.y + m[0][2]*v.z + m[0][3]*w;
        float y = m[1][0]*v.x + m[1][1]*v.y + m[1][2]*v.z + m[1][3]*w;
        float z = m[2][0]*v.x + m[2][1]*v.y + m[2][2]*v.z + m[2][3]*w;
        float wOut = m[3][0]*v.x + m[3][1]*v.y + m[3][2]*v.z + m[3][3]*w;
        
        if (std::abs(wOut) > 0.0001f) {
            return {x/wOut, y/wOut, z/wOut};
        }
        return {x, y, z};
    }
};

// Color
struct Color {
    uint8_t r, g, b;
    
    Color(uint8_t r = 0, uint8_t g = 0, uint8_t b = 0) : r(r), g(g), b(b) {}
    
    Color operator*(float s) const {
        return {
            static_cast<uint8_t>(std::clamp(r * s, 0.0f, 255.0f)),
            static_cast<uint8_t>(std::clamp(g * s, 0.0f, 255.0f)),
            static_cast<uint8_t>(std::clamp(b * s, 0.0f, 255.0f))
        };
    }
};

// Framebuffer
class Framebuffer {
    int width, height;
    std::vector<Color> colorBuffer;
    std::vector<float> depthBuffer;
    
public:
    Framebuffer(int w, int h) : width(w), height(h), 
        colorBuffer(w * h), depthBuffer(w * h, 1e9f) {}
    
    void clear(Color c = {30, 30, 40}) {
        std::fill(colorBuffer.begin(), colorBuffer.end(), c);
        std::fill(depthBuffer.begin(), depthBuffer.end(), 1e9f);
    }
    
    void setPixel(int x, int y, float z, Color c) {
        if (x < 0 || x >= width || y < 0 || y >= height) return;
        
        int idx = y * width + x;
        if (z < depthBuffer[idx]) {
            depthBuffer[idx] = z;
            colorBuffer[idx] = c;
        }
    }
    
    void savePPM(const std::string& filename) {
        std::ofstream file(filename);
        file << "P3\n" << width << " " << height << "\n255\n";
        
        for (int y = 0; y < height; y++) {
            for (int x = 0; x < width; x++) {
                Color& c = colorBuffer[y * width + x];
                file << (int)c.r << " " << (int)c.g << " " << (int)c.b << " ";
            }
            file << "\n";
        }
    }
    
    int getWidth() const { return width; }
    int getHeight() const { return height; }
};

// Triangle
struct Triangle {
    Vec3 v[3];
    Color color;
};

// Renderer
class Renderer {
    Framebuffer& fb;
    Mat4 projection;
    Mat4 view;
    Mat4 model;
    Vec3 lightDir;
    
public:
    Renderer(Framebuffer& f) : fb(f), lightDir({0.3f, -0.8f, -0.5f}) {
        lightDir = lightDir.normalize();
        
        float aspect = (float)fb.getWidth() / fb.getHeight();
        projection = Mat4::perspective(3.14159f / 3, aspect, 0.1f, 100.0f);
        view = Mat4::translation(0, 0, -5);
        model = Mat4::identity();
    }
    
    void setModel(const Mat4& m) { model = m; }
    
    void drawTriangle(const Triangle& tri) {
        // Transform vertices
        Mat4 mvp = projection * view * model;
        
        Vec3 screenVerts[3];
        Vec3 worldVerts[3];
        
        for (int i = 0; i < 3; i++) {
            worldVerts[i] = model.transform(tri.v[i]);
            Vec3 clip = mvp.transform(tri.v[i]);
            
            // NDC to screen
            screenVerts[i].x = (clip.x + 1) * 0.5f * fb.getWidth();
            screenVerts[i].y = (1 - clip.y) * 0.5f * fb.getHeight();
            screenVerts[i].z = clip.z;
        }
        
        // Face normal for lighting
        Vec3 edge1 = worldVerts[1] - worldVerts[0];
        Vec3 edge2 = worldVerts[2] - worldVerts[0];
        Vec3 normal = edge1.cross(edge2).normalize();
        
        // Backface culling
        if (normal.z > 0) return;
        
        // Simple diffuse lighting
        float intensity = std::max(0.2f, -normal.dot(lightDir));
        Color shadedColor = tri.color * intensity;
        
        // Rasterize
        rasterize(screenVerts, shadedColor);
    }
    
private:
    void rasterize(Vec3* v, Color c) {
        // Bounding box
        int minX = std::max(0, (int)std::min({v[0].x, v[1].x, v[2].x}));
        int maxX = std::min(fb.getWidth()-1, (int)std::max({v[0].x, v[1].x, v[2].x}));
        int minY = std::max(0, (int)std::min({v[0].y, v[1].y, v[2].y}));
        int maxY = std::min(fb.getHeight()-1, (int)std::max({v[0].y, v[1].y, v[2].y}));
        
        for (int y = minY; y <= maxY; y++) {
            for (int x = minX; x <= maxX; x++) {
                float px = x + 0.5f, py = y + 0.5f;
                
                // Barycentric coordinates
                float w0 = edgeFunction(v[1], v[2], px, py);
                float w1 = edgeFunction(v[2], v[0], px, py);
                float w2 = edgeFunction(v[0], v[1], px, py);
                
                if (w0 >= 0 && w1 >= 0 && w2 >= 0) {
                    float area = edgeFunction(v[0], v[1], v[2].x, v[2].y);
                    w0 /= area; w1 /= area; w2 /= area;
                    
                    float z = w0 * v[0].z + w1 * v[1].z + w2 * v[2].z;
                    fb.setPixel(x, y, z, c);
                }
            }
        }
    }
    
    float edgeFunction(const Vec3& a, const Vec3& b, float cx, float cy) {
        return (cx - a.x) * (b.y - a.y) - (cy - a.y) * (b.x - a.x);
    }
};

// Create a cube mesh
std::vector<Triangle> createCube(Color c) {
    std::vector<Triangle> tris;
    
    Vec3 vertices[8] = {
        {-1,-1,-1}, {1,-1,-1}, {1,1,-1}, {-1,1,-1},
        {-1,-1,1}, {1,-1,1}, {1,1,1}, {-1,1,1}
    };
    
    int faces[12][3] = {
        // Front
        {0,1,2}, {0,2,3},
        // Back
        {5,4,7}, {5,7,6},
        // Left
        {4,0,3}, {4,3,7},
        // Right
        {1,5,6}, {1,6,2},
        // Top
        {3,2,6}, {3,6,7},
        // Bottom
        {4,5,1}, {4,1,0}
    };
    
    Color colors[6] = {
        {255, 100, 100}, {100, 255, 100}, {100, 100, 255},
        {255, 255, 100}, {255, 100, 255}, {100, 255, 255}
    };
    
    for (int i = 0; i < 12; i++) {
        Triangle t;
        t.v[0] = vertices[faces[i][0]];
        t.v[1] = vertices[faces[i][1]];
        t.v[2] = vertices[faces[i][2]];
        t.color = colors[i / 2];
        tris.push_back(t);
    }
    
    return tris;
}

int main() {
    Framebuffer fb(640, 480);
    Renderer renderer(fb);
    
    auto cube = createCube({200, 150, 100});
    
    // Rotate cube
    float angle = 0.8f;
    Mat4 transform = Mat4::rotationY(angle) * Mat4::rotationX(angle * 0.5f);
    renderer.setModel(transform);
    
    fb.clear();
    
    for (const auto& tri : cube) {
        renderer.drawTriangle(tri);
    }
    
    fb.savePPM("render.ppm");
    std::cout << "Rendered to render.ppm\n";
    std::cout << "Convert with: convert render.ppm render.png\n";
    
    return 0;
}
```

## Key Concepts
- **MVP transformation**: Model → View → Projection
- **Perspective projection**: 3D to 2D
- **Rasterization**: Triangle filling
- **Barycentric coordinates**: Point-in-triangle test
- **Z-buffer**: Depth sorting
- **Backface culling**: Skip hidden faces
