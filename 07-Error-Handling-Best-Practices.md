# 07 - Error Handling dan Best Practices

## Error Handling

### Jenis Exception di JDBC

#### 1. SQLException

Error saat operasi database:

```java
try {
    Connection conn = DriverManager.getConnection(url, user, pass);
    // ... operasi database
} catch (SQLException e) {
    System.out.println("SQL Error: " + e.getMessage());
    System.out.println("SQL State: " + e.getSQLState());
    System.out.println("Error Code: " + e.getErrorCode());
}
```

**Informasi SQLException:**
- `getMessage()` - Pesan error
- `getSQLState()` - Kode status SQL (5 digit)
- `getErrorCode()` - Kode error vendor-specific

#### 2. ClassNotFoundException

Driver JDBC tidak ditemukan:

```java
try {
    Class.forName("com.mysql.cj.jdbc.Driver");
} catch (ClassNotFoundException e) {
    System.out.println("Driver tidak ditemukan!");
    System.out.println("Tambahkan MySQL Connector JAR ke classpath");
}
```

### Error Handling Pattern

#### Basic Try-Catch

```java
Connection conn = null;
Statement stmt = null;
ResultSet rs = null;

try {
    conn = DatabaseHelper.getConnection();
    stmt = conn.createStatement();
    rs = stmt.executeQuery("SELECT * FROM mahasiswa");

    while (rs.next()) {
        System.out.println(rs.getString("nama"));
    }

} catch (SQLException e) {
    System.err.println("Error: " + e.getMessage());
    e.printStackTrace();

} finally {
    // Selalu close di finally block
    try {
        if (rs != null) rs.close();
        if (stmt != null) stmt.close();
        if (conn != null) conn.close();
    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

#### Try-With-Resources (Recommended)

```java
try (Connection conn = DatabaseHelper.getConnection();
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery("SELECT * FROM mahasiswa")) {

    while (rs.next()) {
        System.out.println(rs.getString("nama"));
    }

} catch (SQLException e) {
    System.err.println("Error: " + e.getMessage());
}
// Auto-close, tidak perlu finally block
```

### Common Error Codes

| Error Code | Deskripsi | Solusi |
|------------|-----------|--------|
| 1045 | Access denied | Check username/password |
| 1062 | Duplicate entry | Primary key atau unique key duplikat |
| 1064 | Syntax error | Check SQL syntax |
| 1146 | Table doesn't exist | Buat tabel dulu |
| 1054 | Unknown column | Check nama kolom |
| 1451 | Foreign key constraint | Hapus child records dulu |

### Handling Specific Errors

```java
try {
    ps.executeUpdate();

} catch (SQLException e) {
    int errorCode = e.getErrorCode();

    switch (errorCode) {
        case 1062:
            System.out.println("Data sudah ada! NIM duplikat.");
            break;
        case 1146:
            System.out.println("Tabel tidak ditemukan!");
            break;
        case 1054:
            System.out.println("Kolom tidak valid!");
            break;
        default:
            System.out.println("Error: " + e.getMessage());
    }
}
```

## Best Practices

### 1. Selalu Close Resources

❌ **Buruk:**
```java
Connection conn = DatabaseHelper.getConnection();
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM mahasiswa");
// Tidak di-close!
```

✅ **Baik:**
```java
try (Connection conn = DatabaseHelper.getConnection();
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery("SELECT * FROM mahasiswa")) {

    // Process data

} // Auto-close
```

### 2. Gunakan PreparedStatement

❌ **Buruk (SQL Injection):**
```java
String nama = request.getParameter("nama");
String sql = "SELECT * FROM users WHERE nama = '" + nama + "'";
Statement stmt = conn.createStatement();
stmt.executeQuery(sql);
```

✅ **Baik (Aman):**
```java
String nama = request.getParameter("nama");
String sql = "SELECT * FROM users WHERE nama = ?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, nama);
ps.executeQuery();
```

### 3. Jangan Hardcode Credentials

❌ **Buruk:**
```java
String url = "jdbc:mysql://localhost:3306/mydb";
String user = "root";
String pass = "rahasia123";  // Hardcoded!
```

✅ **Baik:**
```java
// db.properties
Properties props = new Properties();
props.load(new FileInputStream("db.properties"));

String url = props.getProperty("db.url");
String user = props.getProperty("db.user");
String pass = props.getProperty("db.password");
```

### 4. Validasi Input

❌ **Buruk:**
```java
public boolean tambah(String nim, String nama, double ipk) {
    // Langsung insert tanpa validasi
    String sql = "INSERT INTO mahasiswa VALUES (?, ?, ?)";
    // ...
}
```

✅ **Baik:**
```java
public boolean tambah(String nim, String nama, double ipk) {
    // Validasi dulu
    if (nim == null || nim.trim().isEmpty()) {
        throw new IllegalArgumentException("NIM tidak boleh kosong");
    }

    if (nama == null || nama.trim().isEmpty()) {
        throw new IllegalArgumentException("Nama tidak boleh kosong");
    }

    if (ipk < 0 || ipk > 4.0) {
        throw new IllegalArgumentException("IPK harus antara 0-4");
    }

    // Baru insert
    String sql = "INSERT INTO mahasiswa VALUES (?, ?, ?)";
    // ...
}
```

### 5. Gunakan Connection Pooling (Aplikasi Besar)

❌ **Buruk untuk production:**
```java
// Buat connection baru setiap query
Connection conn = DriverManager.getConnection(url, user, pass);
```

✅ **Baik untuk production:**
```java
// Pakai HikariCP atau Apache DBCP
HikariDataSource dataSource = new HikariDataSource();
dataSource.setJdbcUrl(url);
dataSource.setUsername(user);
dataSource.setPassword(pass);

Connection conn = dataSource.getConnection();  // Dari pool
```

### 6. Transaction untuk Operasi Multiple

❌ **Buruk:**
```java
// Insert 1
String sql1 = "INSERT INTO orders VALUES (...)";
stmt.executeUpdate(sql1);

// Insert 2
String sql2 = "INSERT INTO order_items VALUES (...)";
stmt.executeUpdate(sql2);

// Jika insert 2 gagal, insert 1 sudah masuk!
```

✅ **Baik:**
```java
Connection conn = null;
try {
    conn = DatabaseHelper.getConnection();
    conn.setAutoCommit(false);  // Start transaction

    // Insert 1
    String sql1 = "INSERT INTO orders VALUES (...)";
    stmt.executeUpdate(sql1);

    // Insert 2
    String sql2 = "INSERT INTO order_items VALUES (...)";
    stmt.executeUpdate(sql2);

    conn.commit();  // Commit jika semua berhasil

} catch (SQLException e) {
    if (conn != null) {
        conn.rollback();  // Rollback jika ada error
    }
} finally {
    if (conn != null) {
        conn.setAutoCommit(true);
    }
}
```

### 7. Logging

❌ **Buruk:**
```java
} catch (SQLException e) {
    // Diam saja, tidak ada informasi
}
```

✅ **Baik:**
```java
import java.util.logging.*;

private static final Logger logger = Logger.getLogger(MahasiswaController.class.getName());

} catch (SQLException e) {
    logger.log(Level.SEVERE, "Error insert mahasiswa", e);
    // Atau pakai System.err untuk simple logging
    System.err.println("Error: " + e.getMessage());
}
```

### 8. Batch Operations untuk Multiple Insert

❌ **Buruk (Slow):**
```java
for (int i = 0; i < 1000; i++) {
    String sql = "INSERT INTO mahasiswa VALUES (?, ?, ?)";
    PreparedStatement ps = conn.prepareStatement(sql);
    ps.setString(1, "NIM" + i);
    ps.setString(2, "Nama" + i);
    ps.setDouble(3, 3.5);
    ps.executeUpdate();  // 1000 query!
}
```

✅ **Baik (Fast):**
```java
String sql = "INSERT INTO mahasiswa VALUES (?, ?, ?)";
PreparedStatement ps = conn.prepareStatement(sql);

for (int i = 0; i < 1000; i++) {
    ps.setString(1, "NIM" + i);
    ps.setString(2, "Nama" + i);
    ps.setDouble(3, 3.5);
    ps.addBatch();  // Tambah ke batch
}

ps.executeBatch();  // Execute semua sekaligus!
```

### 9. Use Enum for Constants

❌ **Buruk:**
```java
if (type.equals("mahasiswa")) { ... }
if (type.equals("dosen")) { ... }
```

✅ **Baik:**
```java
enum UserType {
    MAHASISWA, DOSEN, ADMIN
}

if (type == UserType.MAHASISWA) { ... }
```

### 10. Prepared Statements Reuse

❌ **Buruk:**
```java
for (int i = 0; i < 100; i++) {
    PreparedStatement ps = conn.prepareStatement("INSERT INTO ...");
    ps.setString(1, "Data" + i);
    ps.executeUpdate();
    ps.close();
}
```

✅ **Baik:**
```java
PreparedStatement ps = conn.prepareStatement("INSERT INTO ...");
for (int i = 0; i < 100; i++) {
    ps.setString(1, "Data" + i);
    ps.executeUpdate();
}
ps.close();
```

## Security Best Practices

### 1. Prevent SQL Injection

✅ **Always use PreparedStatement:**
```java
// NEVER do this
String sql = "SELECT * FROM users WHERE name = '" + userInput + "'";

// ALWAYS do this
String sql = "SELECT * FROM users WHERE name = ?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, userInput);
```

### 2. Encrypt Sensitive Data

```java
// Jangan simpan password plain text
String password = "rahasia123";  // ❌

// Gunakan hashing (BCrypt, SHA-256, dll)
String hashedPassword = BCrypt.hashpw(password, BCrypt.gensalt());  // ✅
```

### 3. Limit Query Results

```java
// Prevent memory overflow
String sql = "SELECT * FROM mahasiswa LIMIT 100";
```

### 4. Use Least Privilege

```sql
-- Jangan pakai root untuk aplikasi
-- Buat user khusus dengan privilege terbatas

CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'pass';
GRANT SELECT, INSERT, UPDATE, DELETE ON mydb.* TO 'app_user'@'localhost';
```

## Performance Best Practices

### 1. Index Database Columns

```sql
-- Untuk kolom yang sering di-search/filter
CREATE INDEX idx_nim ON mahasiswa(nim);
CREATE INDEX idx_nama ON mahasiswa(nama);
```

### 2. Use LIMIT

```java
// Jangan select semua jika tidak perlu
String sql = "SELECT * FROM mahasiswa ORDER BY ipk DESC LIMIT 10";
```

### 3. Close Resources ASAP

```java
try (ResultSet rs = stmt.executeQuery(sql)) {
    while (rs.next()) {
        // Process immediately
    }
} // Langsung close, jangan ditunda
```

### 4. Connection Pooling

```java
// Setup once
HikariConfig config = new HikariConfig();
config.setJdbcUrl(url);
config.setUsername(user);
config.setPassword(pass);
config.setMaximumPoolSize(10);

HikariDataSource ds = new HikariDataSource(config);

// Reuse
Connection conn = ds.getConnection();
```

## Checklist Best Practices

- [ ] Selalu gunakan try-with-resources
- [ ] Gunakan PreparedStatement (bukan Statement)
- [ ] Jangan hardcode credentials
- [ ] Validasi semua input user
- [ ] Handle SQLException dengan baik
- [ ] Log semua error
- [ ] Close semua resources
- [ ] Gunakan transaction untuk operasi multiple
- [ ] Prevent SQL injection
- [ ] Gunakan connection pooling untuk production
- [ ] Index kolom yang sering di-query
- [ ] Batasi jumlah results dengan LIMIT
- [ ] Test koneksi sebelum deploy

## Kesimpulan

Dengan mengikuti best practices:
- ✅ Aplikasi lebih **aman** (security)
- ✅ Aplikasi lebih **cepat** (performance)
- ✅ Aplikasi lebih **stabil** (reliability)
- ✅ Kode lebih **mudah di-maintain**

---

## 🎉 Selamat!

Anda telah menyelesaikan materi JDBC dari dasar hingga best practices. Saatnya praktek membuat aplikasi database sendiri!

### Rekomendasi Project:
1. **Aplikasi Perpustakaan** - Manajemen buku, peminjaman
2. **Aplikasi Toko** - Produk, transaksi, stok
3. **Aplikasi Sekolah** - Siswa, guru, nilai
4. **Aplikasi Klinik** - Pasien, dokter, rekam medis

Semangat coding! 💻

---

**Referensi:**
- [JDBC Best Practices](https://www.baeldung.com/jdbc-best-practices)
- [SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Connection Pooling](https://github.com/brettwooldridge/HikariCP)
