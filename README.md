# Electric Vehicle Data Analysis Dashboard

Dashboard interaktif berbasis **Tableau** untuk menganalisis populasi kendaraan listrik (*Electric Vehicles*), komposisi tipe kendaraan (**BEV** vs **PHEV**), tren tahun model, distribusi geografis berdasarkan negara bagian (*State*), pangsa *make* dan *model* teratas, serta status kelayakan **CAFV** (*Clean Alternative Fuel Vehicle*)[cite: 1].

## Dashboard Preview

![electric-vehicle](electric_vehicle_dashboard.jpg)

## Key Metrics Overview

* **Total Vehicles:** 150.413 unit
* **Average Electric Range:** 67,83 Miles
* **Total BEV Vehicles:** 116.745 unit (77,6% dari total)
* **Total PHEV Vehicles:** 33.668 unit (22,4% dari total)[cite: 1]

## Dashboard Features & Visual Breakdown

* **Interactive Filters:** Penyaringan data dinamis berdasarkan *CAFV Eligibility*, *EV Type*, *Model*, dan *State*.
* **Total Vehicles by Model Year:** Tren pertumbuhan populasi kendaraan listrik dari tahun 2011 hingga 2024 (puncak pada tahun 2023 sebesar 37,1K unit, dengan garis rata-rata 10,7K).
* **Total Vehicles by State:** Peta sebaran jumlah kendaraan di berbagai negara bagian AS.
* **Top 10 Total Vehicles by Make:** Peringkat 10 produsen terbesar dengan parameter dinamis *Top N* (TESLA memimpin dengan 68.939 unit atau 52,70%, diikuti NISSAN 10,32% dan CHEVROLET 9,19%).
* **Total Vehicles by CAFV Eligibility:** Proporsi *CAFV Unknown* (46,34% / 69.697), *CAFV Eligible* (41,81% / 62.887), dan *CAFV Not Eligible* (11,85% / 17.829).
* **Total Vehicles by Model:** Tabel rincian jumlah dan persentase pangsa per model (seperti MODEL Y 18,95%, MODEL 3 18,42%, dan LEAF 8,77%)[cite: 1].

## Dataset & Tools

* **Visualization Tool:** Tableau Desktop / Tableau Public
* **Dataset:** `Electric_Vehicle_Population_Data.zip` (berisi `Electric_Vehicle_Population_Data.csv` yang mencakup atribut *VIN*, *County*, *City*, *State*, *Postal Code*, *Model Year*, *Make*, *Model*, *Electric Vehicle Type*, *CAFV Eligibility*, *Electric Range*, dan *Base MSRP*)[cite: 1]

## How to Use

1. Unduh atau *clone* repositori ini.
2. Ekstrak file `Electric_Vehicle_Population_Data.zip` untuk mendapatkan file sumber `Electric_Vehicle_Population_Data.csv`.
3. Buka workbook Tableau (`.twb` / `.twbx`) dan arahkan sumber data (*data source*) ke file CSV yang sudah diekstrak.

AUTHOR
Siti Fadilah Nurkhotimah
