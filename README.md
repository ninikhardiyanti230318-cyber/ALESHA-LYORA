# ALESHA LYORA
TUGAS 2

🚀 *MISI PRAKTIKUM 2: Aplikasi Kalkulator Menu Sederhana*

*Spesifikasi Program:*
1. Tampilkan pilihan menu operasi sederhana:
   - `1. Penjumlahan (+)`
   - `2. Pengurangan (-)`
   - `3. Perkalian (*)`
   - `4. Pembagian (/)`
   - `5. Keluar`
2. Minta input pilihan menu dan dua buah angka dari pengguna.
3. Lakukan validasi sederhana untuk pembagian dengan angka nol (`0`) dan pilihan menu yang tidak tersedia.
4. Gunakan perulangan (`while`) agar program terus berjalan sampai pengguna memilih menu *Keluar*.

*Format Pengumpulan:*
Kirimkan *screenshot* kode dan hasil *output* dari Programiz https://www.programiz.com/python-programming/online-compiler/

Silakan dikerjakan dengan teliti. Jika ada kendala saat menjalankan di Programiz, silakan diskusikan di grup ini. Terima kasih.


    def tambah(a: float, b: float) -> float:
    """Menjumlahkan dua angka."""
    return a + b

    def kurang(a: float, b: float) -> float:
    """Mengurangkan dua angka."""
    return a - b

    def kali(a: float, b: float) -> float:
    """Mengalikan dua angka."""
    return a * b

    def bagi(a: float, b: float) -> float:
    """Membagi dua angka. Pembagi tidak boleh nol."""
    return a / b

    def faktorial(n: int) -> int:
    """Menghitung faktorial n. n harus bulat dan >= 0."""
    hasil: int = 1
    for i in range(1, n + 1):
        hasil *= i
    return hasil

    def input_angka(pesan: str) -> float:
    """Meminta input angka, ulangi jika input bukan angka."""
    while True:
        try:
            return float(input(pesan))
        except ValueError:
            print("Error: Input harus berupa angka. Coba lagi.")

    def input_bilangan_bulat(pesan: str) -> int:
    """Meminta input bilangan bulat untuk faktorial."""
    while True:
        try:
            nilai: float = float(input(pesan))
            # Cek apakah bilangan bulat
            if nilai != int(nilai):
                print("Error: Faktorial harus bilangan bulat.")
                continue
            nilai_int: int = int(nilai)
            # Cek apakah non-negatif
            if nilai_int < 0:
                print("Error: Faktorial tidak boleh negatif.")
                continue
            return nilai_int
        except ValueError:
            print("Error: Input harus berupa angka. Coba lagi.")

    def tampilkan_menu() -> None:
    """Menampilkan menu utama."""
    print("\n=== KALKULATOR MENU ===")
    print("1. Penjumlahan")
    print("2. Pengurangan")
    print("3. Perkalian")
    print("4. Pembagian")
    print("5. Faktorial")
    print("6. Keluar")

    def main() -> None:
    """Fungsi utama program."""
    while True:
        tampilkan_menu()
        pilihan: str = input("Pilih menu (1-6): ")

    if pilihan == "1":
            a = input_angka("Masukkan angka pertama: ")
            b = input_angka("Masukkan angka kedua: ")
            print(f"Hasil: {a} + {b} = {tambah(a, b)}")

        elif pilihan == "2":
            a = input_angka("Masukkan angka pertama: ")
            b = input_angka("Masukkan angka kedua: ")
            print(f"Hasil: {a} - {b} = {kurang(a, b)}")

        elif pilihan == "3":
            a = input_angka("Masukkan angka pertama: ")
            b = input_angka("Masukkan angka kedua: ")
            print(f"Hasil: {a} x {b} = {kali(a, b)}")

        elif pilihan == "4":
            a = input_angka("Masukkan angka pertama: ")
            b = input_angka("Masukkan angka kedua: ")
            # Validasi pembagian nol
            if b == 0:
                print("Error: Tidak bisa membagi dengan nol.")
            else:
                # Format 2 desimal sesuai spesifikasi
                print(f"Hasil: {a} : {b} = {bagi(a, b):.2f}")

        elif pilihan == "5":
            n = input_bilangan_bulat("Masukkan bilangan bulat non-negatif: ")
            print(f"Hasil: {n}! = {faktorial(n)}")

        elif pilihan == "6":
            print("Terima kasih. Program selesai.")
            break

        else:
            print("Error: Pilihan tidak valid. Pilih 1-6.")

    if __name__ == "__main__":
    main()
