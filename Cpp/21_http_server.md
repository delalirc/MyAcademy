# ⚡ Project 21: HTTP Server

## Overview
Build an HTTP/1.1 server with socket programming.

## Learning Objectives
- Socket programming
- HTTP protocol
- Request/response parsing
- Concurrent connections

## Implementation

```cpp
#include <iostream>
#include <string>
#include <sstream>
#include <map>
#include <functional>
#include <thread>
#include <vector>

#ifdef _WIN32
    #include <winsock2.h>
    #include <ws2tcpip.h>
    #pragma comment(lib, "ws2_32.lib")
#else
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <unistd.h>
    #define SOCKET int
    #define INVALID_SOCKET -1
    #define closesocket close
#endif

struct Request {
    std::string method;
    std::string path;
    std::string version;
    std::map<std::string, std::string> headers;
    std::string body;
    std::map<std::string, std::string> query;
    
    static Request parse(const std::string& raw) {
        Request req;
        std::istringstream stream(raw);
        std::string line;
        
        // Request line
        std::getline(stream, line);
        std::istringstream reqLine(line);
        reqLine >> req.method >> req.path >> req.version;
        
        // Parse query string
        size_t qpos = req.path.find('?');
        if (qpos != std::string::npos) {
            std::string queryStr = req.path.substr(qpos + 1);
            req.path = req.path.substr(0, qpos);
            
            std::istringstream qstream(queryStr);
            std::string pair;
            while (std::getline(qstream, pair, '&')) {
                size_t eq = pair.find('=');
                if (eq != std::string::npos) {
                    req.query[pair.substr(0, eq)] = pair.substr(eq + 1);
                }
            }
        }
        
        // Headers
        while (std::getline(stream, line) && line != "\r" && !line.empty()) {
            size_t colon = line.find(':');
            if (colon != std::string::npos) {
                std::string key = line.substr(0, colon);
                std::string value = line.substr(colon + 1);
                // Trim
                while (!value.empty() && (value[0] == ' ' || value[0] == '\r')) {
                    value.erase(0, 1);
                }
                while (!value.empty() && (value.back() == '\r' || value.back() == '\n')) {
                    value.pop_back();
                }
                req.headers[key] = value;
            }
        }
        
        // Body
        std::stringstream bodyStream;
        bodyStream << stream.rdbuf();
        req.body = bodyStream.str();
        
        return req;
    }
};

struct Response {
    int status = 200;
    std::string statusText = "OK";
    std::map<std::string, std::string> headers;
    std::string body;
    
    Response& setStatus(int code, const std::string& text) {
        status = code;
        statusText = text;
        return *this;
    }
    
    Response& setHeader(const std::string& key, const std::string& value) {
        headers[key] = value;
        return *this;
    }
    
    Response& setBody(const std::string& content, const std::string& type = "text/html") {
        body = content;
        headers["Content-Type"] = type;
        headers["Content-Length"] = std::to_string(body.size());
        return *this;
    }
    
    Response& json(const std::string& content) {
        return setBody(content, "application/json");
    }
    
    Response& html(const std::string& content) {
        return setBody(content, "text/html");
    }
    
    std::string toString() const {
        std::ostringstream ss;
        ss << "HTTP/1.1 " << status << " " << statusText << "\r\n";
        for (const auto& [key, value] : headers) {
            ss << key << ": " << value << "\r\n";
        }
        ss << "\r\n" << body;
        return ss.str();
    }
};

using Handler = std::function<Response(const Request&)>;

class HttpServer {
    SOCKET serverSocket = INVALID_SOCKET;
    int port;
    std::map<std::string, std::map<std::string, Handler>> routes;
    bool running = false;
    
public:
    HttpServer(int p) : port(p) {}
    
    ~HttpServer() {
        stop();
    }
    
    void get(const std::string& path, Handler handler) {
        routes["GET"][path] = handler;
    }
    
    void post(const std::string& path, Handler handler) {
        routes["POST"][path] = handler;
    }
    
    bool start() {
#ifdef _WIN32
        WSADATA wsaData;
        if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0) {
            std::cerr << "WSAStartup failed\n";
            return false;
        }
#endif
        
        serverSocket = socket(AF_INET, SOCK_STREAM, 0);
        if (serverSocket == INVALID_SOCKET) {
            std::cerr << "Socket creation failed\n";
            return false;
        }
        
        // Allow reuse
        int opt = 1;
        setsockopt(serverSocket, SOL_SOCKET, SO_REUSEADDR, 
                   (const char*)&opt, sizeof(opt));
        
        sockaddr_in addr{};
        addr.sin_family = AF_INET;
        addr.sin_addr.s_addr = INADDR_ANY;
        addr.sin_port = htons(port);
        
        if (bind(serverSocket, (sockaddr*)&addr, sizeof(addr)) < 0) {
            std::cerr << "Bind failed\n";
            return false;
        }
        
        if (listen(serverSocket, 10) < 0) {
            std::cerr << "Listen failed\n";
            return false;
        }
        
        running = true;
        std::cout << "Server running on http://localhost:" << port << "\n";
        
        while (running) {
            sockaddr_in clientAddr{};
            socklen_t clientLen = sizeof(clientAddr);
            SOCKET clientSocket = accept(serverSocket, 
                                         (sockaddr*)&clientAddr, &clientLen);
            
            if (clientSocket != INVALID_SOCKET) {
                std::thread(&HttpServer::handleClient, this, clientSocket).detach();
            }
        }
        
        return true;
    }
    
    void stop() {
        running = false;
        if (serverSocket != INVALID_SOCKET) {
            closesocket(serverSocket);
        }
#ifdef _WIN32
        WSACleanup();
#endif
    }
    
private:
    void handleClient(SOCKET clientSocket) {
        char buffer[8192] = {0};
        int bytesRead = recv(clientSocket, buffer, sizeof(buffer) - 1, 0);
        
        if (bytesRead > 0) {
            Request req = Request::parse(buffer);
            Response res;
            
            std::cout << req.method << " " << req.path << "\n";
            
            // Route matching
            auto methodRoutes = routes.find(req.method);
            if (methodRoutes != routes.end()) {
                auto handler = methodRoutes->second.find(req.path);
                if (handler != methodRoutes->second.end()) {
                    res = handler->second(req);
                } else {
                    res.setStatus(404, "Not Found")
                       .html("<h1>404 Not Found</h1>");
                }
            } else {
                res.setStatus(405, "Method Not Allowed")
                   .html("<h1>405 Method Not Allowed</h1>");
            }
            
            std::string response = res.toString();
            send(clientSocket, response.c_str(), response.size(), 0);
        }
        
        closesocket(clientSocket);
    }
};

int main() {
    HttpServer server(8080);
    
    // Routes
    server.get("/", [](const Request&) {
        return Response().html(R"(
            <!DOCTYPE html>
            <html>
            <head><title>C++ HTTP Server</title></head>
            <body>
                <h1>Welcome to C++ HTTP Server!</h1>
                <ul>
                    <li><a href="/hello">Hello</a></li>
                    <li><a href="/api/time">API: Current Time</a></li>
                    <li><a href="/greet?name=World">Greet</a></li>
                </ul>
            </body>
            </html>
        )");
    });
    
    server.get("/hello", [](const Request&) {
        return Response().html("<h1>Hello, World!</h1>");
    });
    
    server.get("/api/time", [](const Request&) {
        time_t now = time(nullptr);
        std::string json = R"({"time": ")" + std::string(ctime(&now));
        json.pop_back();  // Remove newline
        json += R"("})";
        return Response().json(json);
    });
    
    server.get("/greet", [](const Request& req) {
        std::string name = "Guest";
        auto it = req.query.find("name");
        if (it != req.query.end()) {
            name = it->second;
        }
        return Response().html("<h1>Hello, " + name + "!</h1>");
    });
    
    server.post("/api/echo", [](const Request& req) {
        return Response().json(req.body);
    });
    
    std::cout << "Starting server...\n";
    server.start();
    
    return 0;
}
```

## Compile & Run
```bash
# Linux/macOS
g++ -std=c++17 -pthread -o server server.cpp && ./server

# Windows
cl /EHsc /std:c++17 server.cpp ws2_32.lib
```

## Key Concepts
- **Sockets**: Network communication
- **HTTP parsing**: Request/response format
- **Routing**: URL to handler mapping
- **Threads**: Concurrent connections
