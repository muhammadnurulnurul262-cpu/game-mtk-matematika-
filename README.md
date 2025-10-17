import random
import time
import json
import os
from datetime import datetime

# File untuk menyimpan high score
HS_FILE = "mtk_highscore.json"

# Daftar mode permainan
MODES = {
    "1": "Penjumlahan",
    "2": "Pengurangan",
    "3": "Perkalian",
    "4": "Campur"
}

# Daftar level kesulitan
LEVELS = {
    "1": ("Mudah", (1, 10)),    # Angka dari 1 hingga 10
    "2": ("Sedang", (5, 20)),   # Angka dari 5 hingga 20
    "3": ("Sulit", (10, 50)),   # Angka dari 10 hingga 50
}

def load_highscores():
    if os.path.exists(HS_FILE):
        try:
            with open(HS_FILE, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            return []  # Kembalikan list kosong jika ada error
    return []

def save_highscores(data):
    try:
        with open(HS_FILE, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)
    except Exception:
        print("Gagal menyimpan high score.")  # Tambahkan pesan error untuk debugging

def show_highscores(limit=10):
    hs = load_highscores()
    if not hs:
        print("Belum ada high score.")
        return
    print("\n🏆 HIGH SCORE TERATAS")
    hs_sorted = sorted(hs, key=lambda x: x["skor"], reverse=True)[:limit]
    for i, item in enumerate(hs_sorted, 1):
        print(f"{i:>2}. {item['nama']:<12} | Skor: {item['skor']:<4} | Mode: {item['mode']:<11} | Level: {item['level']} | {item['tgl']}")
    print()

def buat_soal(mode_kode, level_range):
    a = random.randint(*level_range)
    b = random.randint(*level_range)

    if mode_kode == "1":  # Penjumlahan
        teks = f"{a} + {b} = ?"
        jawab = a + b
    elif mode_kode == "2":  # Pengurangan
        if a < b:
            a, b = b, a  # Pastikan hasil tidak negatif
        teks = f"{a} - {b} = ?"
        jawab = a - b
    elif mode_kode == "3":  # Perkalian
        teks = f"{a} × {b} = ?"
        jawab = a * b
    elif mode_kode == "4":  # Campur
        op = random.choice(["+", "-", "×"])
        if op == "+":
            teks = f"{a} + {b} = ?"
            jawab = a + b
        elif op == "-":
            if a < b:
                a, b = b, a
            teks = f"{a} - {b} = ?"
            jawab = a - b
        else:
            teks = f"{a} × {b} = ?"
            jawab = a * b
    else:
        # Default ke penjumlahan jika mode tidak valid
        teks = f"{a} + {b} = ?"
        jawab = a + b
    return teks, jawab

def minta_int(prompt, allow_blank=False):
    while True:
        s = input(prompt).strip()
        if allow_blank and s == "":
            return None
        if s.lower() in ["keluar", "exit", "quit"]:
            return "KELUAR"
        try:
            return int(s)
        except ValueError:
            print("Masukkan angka yang valid (atau ketik 'keluar' untuk berhenti).")

def main_menu():
    print("="*42)
    print("🧠  GAME MTK SEDERHANA - Pydroid 3")
    print("="*42)
    print("Pilih Mode:")
    for k, v in MODES.items():
        print(f" {k}. {v}")
    mode = input("Masukkan pilihan mode (1-4): ").strip()
    if mode not in MODES:
        print("Pilihan mode tidak valid, default ke Campur.")
        mode = "4"

    print("\nPilih Tingkat Kesulitan:")
    for k, (nama, _rng) in LEVELS.items():
        print(f" {k}. {nama}")
    lvl = input("Masukkan pilihan level (1-3): ").strip()
    if lvl not in LEVELS:
        print("Pilihan level tidak valid, default ke Sedang.")
        lvl = "2"

    jml = minta_int("\nBerapa jumlah soal? (misal 10): ")
    if jml == "KELUAR":
        return None
    if isinstance(jml, int) and jml <= 0:
        print("Jumlah soal harus > 0. Default 10.")
        jml = 10
    if not isinstance(jml, int):
        jml = 10

    return mode, lvl, jml

def play_final():
    nama = input("Masukkan nama kamu: ").strip() or "Pemain"
    print(f"Hai, {nama}! Selamat bermain.\n(Ketik 'keluar' kapan saja untuk berhenti)\n")

    while True:
        pilihan = main_menu()
        if pilihan is None:
            print("Sampai jumpa!")
            return
        mode, lvl, jml = pilihan

        level_name, level_range = LEVELS[lvl]
        mode_name = MODES[mode]

        print(f"\nMode: {mode_name} | Level: {level_name} | Soal: {jml}")
        print("Tips: Tekan Enter setelah mengetik jawaban. Kosongkan jawaban untuk melewati soal.\n")

        benar = 0
        total_waktu = 0.0
        streak = 0
        total_poin = 0

        for i in range(1, jml + 1):
            teks, jawab = buat_soal(mode, level_range)
            print(f"Soal {i}/{jml}: {teks}")

            t0 = time.time()
            s = input("Jawab (atau kosong untuk lewati): ").strip()
            t1 = time.time()
            dt = t1 - t0
            total_waktu += dt

            if s.lower() in ["keluar", "exit", "quit"]:
                print("Kamu memilih keluar dari permainan.")
                break
            if s == "":
                print(f"Dilewati. Jawaban benar: {jawab}\n")
                streak = 0
                continue

            try:
                user_ans = int(s)
            except ValueError:
                print(f"Input tidak valid. Jawaban benar: {jawab}\n")
                streak = 0
                continue

            if user_ans == jawab:
                bonus = max(0, 5 - int(dt))  # Bonus kecepatan
                poin = 10 + bonus
                streak += 1
                if streak >= 3:
                    poin += 2  # Bonus streak
                total_poin += poin
                benar += 1
                extra = []
                if bonus > 0:
                    extra.append(f"+{bonus} cepat")
                if streak >= 3:
                    extra.append("+2 streak")
                info_extra = f" ({', '.join(extra)})" if extra else ""
                print(f"✅ Benar! +{poin} poin{info_extra}. Waktu: {dt:.1f}s\n")
            else:
                print(f"❌ Salah. Jawaban benar: {jawab}\n")
                streak = 0

        rata_waktu = (total_waktu / max(1, benar)) if benar > 0 else total_waktu
        print("="*42)
        print("HASIL AKHIR")
        print(f"Nama         : {nama}")
        print(f"Mode         : {mode_name}")
        print(f"Level        : {level_name}")
        print(f"Soal dijawab : {benar}/{jml}")
        print(f"Skor total   : {total_poin}")
        print(f"Rata waktu/benar: {rata_waktu:.2f}s")
        print("="*42)

        # Simpan high score
        hs = load_highscores()
        hs.append({
            "nama": nama,
            "skor": total_poin,
            "mode": mode_name,
            "level": level_name,
            "tgl": datetime.now().strftime("%Y-%m-%d %H:%M")
        })
        save_highscores(hs)

        # Tampilkan papan skor
        show_highscores()

        lagi = input("Main lagi? (y/n): ").strip().lower()
        if lagi != "y":
            print("Terima kasih bermain! 👋")
            break

if __name__ == "__main__":
    play_final()
