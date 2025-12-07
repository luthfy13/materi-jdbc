# 06 - DB Helper / Controller Pattern

## Apa itu DB Helper?

**DB Helper** atau **Database Controller** adalah class yang berisi semua fungsi untuk mengakses database. Ini adalah pattern untuk mengorganisir kode database agar:
- ✅ Tidak berantakan
- ✅ Mudah di-maintain
- ✅ Reusable (bisa dipakai dimana saja)
- ✅ Terpisah dari UI

## Konsep Dasar

Tanpa DB Helper:
```
FormMahasiswa.java
  ↓ SQL query langsung di sini
  ↓ Koneksi database di sini
  ↓ Semua tercampur!
```

Dengan DB Helper:
```
FormMahasiswa.java → MahasiswaController.java → Database
     (UI)                (DB Helper)             (MySQL)
```

## Struktur DB Helper

```java
public class MahasiswaController {

    // 1. KONEKSI
    private Connection conn;

    // 2. CONSTRUCTOR
    public MahasiswaController() {
        this.conn = DatabaseHelper.getConnection();
    }

    // 3. CREATE
    public boolean tambah(String nim, String nama, String jurusan, double ipk) {
        // SQL INSERT
    }

    // 4. READ
    public ArrayList<Object[]> getAll() {
        // SQL SELECT
    }

    // 5. UPDATE
    public boolean update(String nim, String nama, String jurusan, double ipk) {
        // SQL UPDATE
    }

    // 6. DELETE
    public boolean hapus(String nim) {
        // SQL DELETE
    }
}
```

## Implementasi Lengkap

```java
package controller;

import helper.DatabaseHelper;
import java.sql.*;
import java.util.ArrayList;

public class MahasiswaController {

    private Connection conn;

    /**
     * Constructor - inisialisasi koneksi
     */
    public MahasiswaController() {
        try {
            this.conn = DatabaseHelper.getConnection();
        } catch (Exception e) {
            System.err.println("Koneksi gagal: " + e.getMessage());
        }
    }

    /**
     * CREATE - Tambah mahasiswa baru
     */
    public boolean tambah(String nim, String nama, String jurusan, double ipk) {
        String sql = "INSERT INTO mahasiswa (nim, nama, jurusan, ipk) VALUES (?, ?, ?, ?)";

        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, nim);
            ps.setString(2, nama);
            ps.setString(3, jurusan);
            ps.setDouble(4, ipk);

            int result = ps.executeUpdate();
            return result > 0;

        } catch (SQLException e) {
            System.err.println("Error insert: " + e.getMessage());
            return false;
        }
    }

    /**
     * READ - Ambil semua data mahasiswa
     */
    public ArrayList<Object[]> getAll() {
        ArrayList<Object[]> dataList = new ArrayList<>();
        String sql = "SELECT * FROM mahasiswa ORDER BY nama";

        try (Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {

            while (rs.next()) {
                Object[] row = {
                    rs.getInt("id"),
                    rs.getString("nim"),
                    rs.getString("nama"),
                    rs.getString("jurusan"),
                    rs.getDouble("ipk")
                };
                dataList.add(row);
            }

        } catch (SQLException e) {
            System.err.println("Error select: " + e.getMessage());
        }

        return dataList;
    }

    /**
     * READ - Cari berdasarkan NIM
     */
    public Object[] getByNIM(String nim) {
        String sql = "SELECT * FROM mahasiswa WHERE nim = ?";

        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, nim);
            ResultSet rs = ps.executeQuery();

            if (rs.next()) {
                return new Object[] {
                    rs.getInt("id"),
                    rs.getString("nim"),
                    rs.getString("nama"),
                    rs.getString("jurusan"),
                    rs.getDouble("ipk")
                };
            }

        } catch (SQLException e) {
            System.err.println("Error: " + e.getMessage());
        }

        return null;  // Tidak ditemukan
    }

    /**
     * UPDATE - Update data mahasiswa
     */
    public boolean update(String nim, String nama, String jurusan, double ipk) {
        String sql = "UPDATE mahasiswa SET nama = ?, jurusan = ?, ipk = ? WHERE nim = ?";

        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, nama);
            ps.setString(2, jurusan);
            ps.setDouble(3, ipk);
            ps.setString(4, nim);

            int result = ps.executeUpdate();
            return result > 0;

        } catch (SQLException e) {
            System.err.println("Error update: " + e.getMessage());
            return false;
        }
    }

    /**
     * DELETE - Hapus mahasiswa
     */
    public boolean hapus(String nim) {
        String sql = "DELETE FROM mahasiswa WHERE nim = ?";

        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, nim);

            int result = ps.executeUpdate();
            return result > 0;

        } catch (SQLException e) {
            System.err.println("Error delete: " + e.getMessage());
            return false;
        }
    }

    /**
     * SEARCH - Cari berdasarkan nama
     */
    public ArrayList<Object[]> cari(String keyword) {
        ArrayList<Object[]> dataList = new ArrayList<>();
        String sql = "SELECT * FROM mahasiswa WHERE nama LIKE ? OR nim LIKE ?";

        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            String pattern = "%" + keyword + "%";
            ps.setString(1, pattern);
            ps.setString(2, pattern);

            ResultSet rs = ps.executeQuery();

            while (rs.next()) {
                Object[] row = {
                    rs.getInt("id"),
                    rs.getString("nim"),
                    rs.getString("nama"),
                    rs.getString("jurusan"),
                    rs.getDouble("ipk")
                };
                dataList.add(row);
            }

        } catch (SQLException e) {
            System.err.println("Error search: " + e.getMessage());
        }

        return dataList;
    }

    /**
     * COUNT - Hitung total mahasiswa
     */
    public int count() {
        String sql = "SELECT COUNT(*) as total FROM mahasiswa";

        try (Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {

            if (rs.next()) {
                return rs.getInt("total");
            }

        } catch (SQLException e) {
            System.err.println("Error count: " + e.getMessage());
        }

        return 0;
    }

    /**
     * Tutup koneksi
     */
    public void close() {
        try {
            if (conn != null && !conn.isClosed()) {
                conn.close();
            }
        } catch (SQLException e) {
            System.err.println("Error close: " + e.getMessage());
        }
    }
}
```

## Penggunaan di Program

### Di Class Main

```java
public class Main {
    public static void main(String[] args) {
        MahasiswaController controller = new MahasiswaController();

        // CREATE
        boolean success = controller.tambah("C111100001", "Andi", "Informatika", 3.75);
        if (success) {
            System.out.println("✓ Data ditambahkan");
        }

        // READ ALL
        ArrayList<Object[]> dataList = controller.getAll();
        for (Object[] row : dataList) {
            System.out.println(row[2] + " - " + row[4]);  // nama - ipk
        }

        // READ BY NIM
        Object[] mahasiswa = controller.getByNIM("C111100001");
        if (mahasiswa != null) {
            System.out.println("Nama: " + mahasiswa[2]);
        }

        // UPDATE
        controller.update("C111100001", "Andi Wijaya", "Informatika", 3.80);

        // DELETE
        controller.hapus("C111100001");

        // SEARCH
        ArrayList<Object[]> hasil = controller.cari("Andi");
        System.out.println("Ditemukan: " + hasil.size() + " data");

        // COUNT
        int total = controller.count();
        System.out.println("Total mahasiswa: " + total);

        // Close
        controller.close();
    }
}
```

### Di Form Swing

```java
public class FormMahasiswa extends JFrame {

    private MahasiswaController controller;

    public FormMahasiswa() {
        initComponents();
        controller = new MahasiswaController();
        loadData();
    }

    private void loadData() {
        // Clear table
        DefaultTableModel model = (DefaultTableModel) tblMahasiswa.getModel();
        model.setRowCount(0);

        // Load dari database
        ArrayList<Object[]> dataList = controller.getAll();

        for (Object[] row : dataList) {
            model.addRow(row);
        }
    }

    private void btnTambahActionPerformed(ActionEvent evt) {
        String nim = txtNIM.getText();
        String nama = txtNama.getText();
        String jurusan = txtJurusan.getText();
        double ipk = Double.parseDouble(txtIPK.getText());

        boolean success = controller.tambah(nim, nama, jurusan, ipk);

        if (success) {
            JOptionPane.showMessageDialog(this, "Data berhasil ditambahkan!");
            loadData();  // Refresh table
            clearForm();
        } else {
            JOptionPane.showMessageDialog(this, "Gagal menambah data!");
        }
    }

    private void btnUpdateActionPerformed(ActionEvent evt) {
        // Similar implementation
    }

    private void btnHapusActionPerformed(ActionEvent evt) {
        // Similar implementation
    }
}
```

## Multiple Controllers

Untuk tabel berbeda, buat controller berbeda:

```
controller/
├── MahasiswaController.java
├── DosenController.java
├── MataKuliahController.java
└── NilaiController.java
```

### Contoh DosenController

```java
public class DosenController {

    private Connection conn;

    public DosenController() {
        this.conn = DatabaseHelper.getConnection();
    }

    public boolean tambah(String nip, String nama, String mataKuliah) {
        String sql = "INSERT INTO dosen (nip, nama, mata_kuliah) VALUES (?, ?, ?)";
        // Implementation...
    }

    public ArrayList<Object[]> getAll() {
        // Implementation...
    }

    // ... methods lain
}
```

## Advanced: Generic Controller

Untuk menghindari duplikasi kode:

```java
public abstract class BaseController {

    protected Connection conn;

    public BaseController() {
        this.conn = DatabaseHelper.getConnection();
    }

    protected int executeUpdate(String sql, Object... params) {
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            for (int i = 0; i < params.length; i++) {
                ps.setObject(i + 1, params[i]);
            }
            return ps.executeUpdate();
        } catch (SQLException e) {
            System.err.println("Error: " + e.getMessage());
            return 0;
        }
    }

    protected ResultSet executeQuery(String sql, Object... params) {
        try {
            PreparedStatement ps = conn.prepareStatement(sql);
            for (int i = 0; i < params.length; i++) {
                ps.setObject(i + 1, params[i]);
            }
            return ps.executeQuery();
        } catch (SQLException e) {
            System.err.println("Error: " + e.getMessage());
            return null;
        }
    }

    public void close() {
        try {
            if (conn != null) conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

**Extend di child controller:**

```java
public class MahasiswaController extends BaseController {

    public boolean tambah(String nim, String nama, String jurusan, double ipk) {
        String sql = "INSERT INTO mahasiswa (nim, nama, jurusan, ipk) VALUES (?, ?, ?, ?)";
        return executeUpdate(sql, nim, nama, jurusan, ipk) > 0;
    }

    // ... methods lain lebih simple
}
```

## Best Practices

1. ✅ **Satu Controller per Table**
   - `MahasiswaController` untuk tabel `mahasiswa`
   - `DosenController` untuk tabel `dosen`

2. ✅ **Return Type Konsisten**
   - `boolean` untuk INSERT/UPDATE/DELETE
   - `ArrayList` untuk SELECT multiple
   - `Object[]` atau `null` untuk SELECT single

3. ✅ **Error Handling**
   - Jangan throw exception ke UI
   - Handle di controller, return false/null

4. ✅ **Close Connection Properly**
   - Tambahkan method `close()`
   - Atau pakai Singleton connection

5. ✅ **Naming Convention**
   - `tambah()`, `getAll()`, `update()`, `hapus()`
   - Atau `create()`, `read()`, `update()`, `delete()`

## Latihan

1. Buat `DosenController` dengan method:
   - `tambah(String nip, String nama, String prodi)`
   - `getAll()`
   - `getByNIP(String nip)`
   - `update(String nip, String nama, String prodi)`
   - `hapus(String nip)`

2. Buat program Main yang menggunakan controller tersebut

3. Integrasikan dengan JFrame/Swing UI

**Next:** [07 - Error Handling dan Best Practices](07-Error-Handling-Best-Practices.md)

---

**Referensi:**
- [DAO Pattern](https://www.baeldung.com/java-dao-pattern)
- [MVC in Java](https://www.geeksforgeeks.org/mvc-design-pattern/)
