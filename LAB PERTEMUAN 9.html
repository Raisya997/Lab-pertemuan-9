<?php

declare(strict_types=1);
// 1. CUSTOM EXCEPTION
class NilaiTidakValidException extends Exception
{
}
class SaldoTidakCukupException extends Exception
{
} 
// 2. CLASS SISWA
class Siswa
{
    private string $nama;
    private int $nilai = 0;

    public function __construct(string $nama = 'Siswa')
    {
        $this->nama = $nama;
    }

    public function getNama(): string
    {
        return $this->nama;
    }

    public function setNilai(int $nilai): void
    {
        if ($nilai < 0 || $nilai > 100) {
            throw new NilaiTidakValidException(
                "Nilai {$nilai} tidak valid. Nilai harus berada di rentang 0 sampai 100."
            );
        }

        $this->nilai = $nilai;
    }

    public function getNilai(): int
    {
        return $this->nilai;
    }
}

// 3. CLASS REKENING
class Rekening
{
    private float $saldo;

    public function __construct(float $saldo)
    {
        if ($saldo < 0) {
            throw new SaldoTidakCukupException("Saldo awal tidak boleh negatif.");
        }

        $this->saldo = $saldo;
    }

    public function tarik(float $jumlah): void
    {
        if ($jumlah <= 0) {
            throw new SaldoTidakCukupException("Jumlah penarikan harus lebih dari 0.");
        }

        if ($jumlah > $this->saldo) {
            throw new SaldoTidakCukupException(
                "Saldo tidak cukup untuk menarik {$jumlah}. Saldo saat ini: {$this->saldo}."
            );
        }

        $this->saldo -= $jumlah;
    }

    public function getSaldo(): float
    {
        return $this->saldo;
    }
}
// ==========================================
// 4. CONTOH EKSEKUSI LANGSUNG
// ==========================================
try {
    (new Siswa('Raisya'))->setNilai(150);
} catch (NilaiTidakValidException $e) {
    echo 'Tertangkap: ' . $e->getMessage() . PHP_EOL;
}

try {
    $rekening = new Rekening(100000);
    $rekening->tarik(150000);
} catch (SaldoTidakCukupException $e) {
    echo 'Tertangkap: ' . $e->getMessage() . PHP_EOL;
}

$rekeningNormal = new Rekening(100000);
$rekeningNormal->tarik(40000);
echo 'Sisa saldo: ' . number_format($rekeningNormal->getSaldo(), 0, ',', '.') . PHP_EOL;
?>