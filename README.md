# T1_CRAWL_DATA_Siti_Rahmatia_W_Ischak
import requests
from bs4 import BeautifulSoup
import pandas as pd
import json

# URL contoh (ganti sesuai target, misalnya portal berita/e-commerce)
url = "https://www.tvonenews.com/berita"

# Request halaman
response = requests.get(url)
soup = BeautifulSoup(response.text, "html.parser")

# Kumpulan data
data = []

# Cari semua artikel (selector bisa berubah tergantung struktur web)
articles = soup.find_all("article")

for art in articles:
    title = art.find("h2").get_text(strip=True) if art.find("h2") else None
    link = art.find("a")["href"] if art.find("a") else None
    summary = art.find("p").get_text(strip=True) if art.find("p") else None

    # Meta tambahan
    img = art.find("img")["src"] if art.find("img") else None

    data.append({
        "title": title,
        "link": link,
        "summary": summary,
        "image": img
    })

# Convert ke DataFrame
df = pd.DataFrame(data)

# Export JSON
with open("scraping_output.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=4)

# Export CSV
df.to_csv("scraping_output.csv", index=False, encoding="utf-8")

# Export Excel
df.to_excel("scraping_output.xlsx", index=False)

print("Scraping selesai. Data berhasil diexport ke JSON, CSV, dan Excel.")
