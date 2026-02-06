# 🐍 Project 8: Async Database Driver

## Overview
Build an async PostgreSQL driver from scratch, implementing the wire protocol, connection pooling, and query execution.

## Learning Objectives
- Implement database wire protocol
- Build async connection handling
- Design prepared statement caching
- Handle binary data encoding/decoding
- Manage connection pools

## Requirements

### Functional
1. Connect to PostgreSQL server
2. Execute queries (SELECT, INSERT, UPDATE, DELETE)
3. Parameterized queries (prevent SQL injection)
4. Transaction support (BEGIN, COMMIT, ROLLBACK)
5. Connection pooling
6. Prepared statements

### Technical
- Pure asyncio (no external drivers)
- PostgreSQL wire protocol v3
- SSL/TLS support
- Binary encoding for types

## Project Structure
```
asyncpg_lite/
├── connection.py    # Connection handling
├── protocol.py      # Wire protocol
├── pool.py          # Connection pool
├── types.py         # Type encoding/decoding
├── cursor.py        # Query execution
└── exceptions.py
```

## Implementation Guide

### Step 1: Protocol Messages
```python
import struct

class Message:
    """PostgreSQL protocol message."""
    
    @staticmethod
    def startup(user, database):
        """Create startup message."""
        params = f"user\x00{user}\x00database\x00{database}\x00\x00"
        length = 4 + 4 + len(params)
        return struct.pack('>II', length, 196608) + params.encode()
    
    @staticmethod
    def query(sql):
        """Create simple query message."""
        data = sql.encode() + b'\x00'
        return b'Q' + struct.pack('>I', len(data) + 4) + data
    
    @staticmethod
    def parse(name, query, param_types):
        """Create parse message for prepared statement."""
        data = name.encode() + b'\x00'
        data += query.encode() + b'\x00'
        data += struct.pack('>H', len(param_types))
        for oid in param_types:
            data += struct.pack('>I', oid)
        return b'P' + struct.pack('>I', len(data) + 4) + data
    
    @staticmethod
    def bind(portal, stmt_name, params):
        """Create bind message."""
        # Format codes, parameter values, result format codes
        pass
    
    @staticmethod
    def execute(portal, max_rows=0):
        """Create execute message."""
        data = portal.encode() + b'\x00' + struct.pack('>I', max_rows)
        return b'E' + struct.pack('>I', len(data) + 4) + data
```

### Step 2: Connection
```python
import asyncio
import ssl

class Connection:
    def __init__(self, host, port, user, password, database):
        self.host = host
        self.port = port
        self.user = user
        self.password = password
        self.database = database
        self.reader = None
        self.writer = None
        self._ready = False
    
    async def connect(self):
        self.reader, self.writer = await asyncio.open_connection(
            self.host, self.port
        )
        
        # Send startup message
        startup = Message.startup(self.user, self.database)
        self.writer.write(startup)
        await self.writer.drain()
        
        # Handle authentication
        await self._authenticate()
        self._ready = True
    
    async def _authenticate(self):
        while True:
            msg_type, data = await self._read_message()
            
            if msg_type == b'R':  # Authentication
                auth_type = struct.unpack('>I', data[:4])[0]
                if auth_type == 0:  # AuthOK
                    break
                elif auth_type == 5:  # MD5 password
                    salt = data[4:8]
                    await self._send_md5_password(salt)
            elif msg_type == b'Z':  # ReadyForQuery
                break
            elif msg_type == b'E':  # Error
                raise Exception(self._parse_error(data))
    
    async def _read_message(self):
        header = await self.reader.read(5)
        msg_type = header[0:1]
        length = struct.unpack('>I', header[1:5])[0]
        data = await self.reader.read(length - 4)
        return msg_type, data
    
    async def execute(self, query, params=None):
        if params:
            return await self._execute_extended(query, params)
        return await self._execute_simple(query)
    
    async def _execute_simple(self, query):
        self.writer.write(Message.query(query))
        await self.writer.drain()
        
        rows = []
        columns = []
        
        while True:
            msg_type, data = await self._read_message()
            
            if msg_type == b'T':  # RowDescription
                columns = self._parse_row_description(data)
            elif msg_type == b'D':  # DataRow
                rows.append(self._parse_data_row(data, columns))
            elif msg_type == b'C':  # CommandComplete
                pass
            elif msg_type == b'Z':  # ReadyForQuery
                break
        
        return rows
    
    async def close(self):
        self.writer.write(b'X\x00\x00\x00\x04')  # Terminate
        await self.writer.drain()
        self.writer.close()
        await self.writer.wait_closed()
```

### Step 3: Connection Pool
```python
import asyncio
from contextlib import asynccontextmanager

class Pool:
    def __init__(self, dsn, min_size=5, max_size=20):
        self.dsn = dsn
        self.min_size = min_size
        self.max_size = max_size
        self._pool = asyncio.Queue(maxsize=max_size)
        self._size = 0
        self._lock = asyncio.Lock()
    
    async def start(self):
        for _ in range(self.min_size):
            conn = await self._create_connection()
            await self._pool.put(conn)
    
    async def _create_connection(self):
        conn = Connection(**self.dsn)
        await conn.connect()
        self._size += 1
        return conn
    
    @asynccontextmanager
    async def acquire(self):
        conn = await self._get_connection()
        try:
            yield conn
        finally:
            await self._pool.put(conn)
    
    async def _get_connection(self):
        try:
            return self._pool.get_nowait()
        except asyncio.QueueEmpty:
            async with self._lock:
                if self._size < self.max_size:
                    return await self._create_connection()
            return await self._pool.get()
    
    async def execute(self, query, params=None):
        async with self.acquire() as conn:
            return await conn.execute(query, params)
```

## Example Usage
```python
async def main():
    pool = Pool({
        'host': 'localhost',
        'port': 5432,
        'user': 'postgres',
        'password': 'secret',
        'database': 'test'
    })
    await pool.start()
    
    rows = await pool.execute("SELECT * FROM users WHERE id = $1", [1])
    print(rows)
```

## Extensions
1. COPY protocol support
2. Listen/Notify
3. Type codecs registry
4. Statement caching
5. Connection health checks
