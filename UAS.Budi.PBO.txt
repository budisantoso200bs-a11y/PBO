class Rekening:
    def __init__(self, nama_pemilik, saldo_awal=0):
        self.nama_pemilik = nama_pemilik
        self.__saldo = saldo_awal

    def get_saldo(self):
        return self.__saldo

    def setor(self, jumlah):
        if jumlah <= 0:
            print(f"Peringatan: Nominal setor ({jumlah}) harus lebih dari 0.")
            return
        self.__saldo += jumlah
        print(f"Setor Rp{jumlah} berhasil. Saldo sekarang: Rp{self.__saldo}")

    def tampilkan_info(self):
        print(f"Nama Pemilik : {self.nama_pemilik}")
        print(f"Saldo        : Rp{self.__saldo}")


class RekeningTabungan(Rekening):
    def __init__(self, nama_pemilik, saldo_awal=0, bunga=0.05):
        super().__init__(nama_pemilik, saldo_awal)
        self.bunga = bunga

    def hitung_bunga(self):
        return int(self.get_saldo() * self.bunga)

    def tampilkan_info(self):
        super().tampilkan_info()
        persen_bunga = int(self.bunga * 100)
        print(f"Bunga        : {persen_bunga}%")
        print(f"Nominal Bunga: Rp{self.hitung_bunga()}")


# Skenario Pengujian Wajib
print("=== Uji Superclass: Rekening ===")
rek_andi = Rekening("Andi", 100000)
rek_andi.setor(-50000)
rek_andi.setor(50000)
rek_andi.tampilkan_info()

print()
print("=== Uji Subclass: RekeningTabungan ===")
rek_budi = RekeningTabungan("Budi", 100000, 0.05)
rek_budi.setor(50000)
print(f"Hasil hitung_bunga(): Rp{rek_budi.hitung_bunga()}")
rek_budi.tampilkan_info()
