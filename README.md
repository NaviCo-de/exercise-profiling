1. Perbedaan pendekatan Performance Testing (JMeter) dan Profiling (IntelliJ Profiler):
   - JMeter (Black/Grey-Box): Pendekatannya adalah menguji aplikasi dari luar. JMeter mensimulasikan beban (load) dengan mengirimkan banyak request (seolah-olah ada ribuan pengguna nyata) untuk melihat bagaimana sistem merespons di bawah tekanan. Fokus utamanya adalah pada metrik sistem secara keseluruhan seperti Response Time, Throughput (Request per Second), dan Error Rate.
   - IntelliJ Profiler (White-Box): Pendekatannya adalah menganalisis aplikasi dari dalam. Profiler "membedah" eksekusi kode di dalam Java Virtual Machine (JVM). Fokus utamanya adalah melihat bagaimana aplikasi mengonsumsi sumber daya mesin secara spesifik, seperti method mana yang memakan waktu eksekusi paling lama (CPU time) atau object apa yang paling banyak menghabiskan memori (Memory allocation).
2. Bagaimana proses profiling membantu mengidentifikasi titik lemah aplikasi?
Proses profiling merekam jejak eksekusi (call stack) dari setiap baris kode yang berjalan. Ini membantu mengidentifikasi titik lemah dengan cara:
    - Mendeteksi CPU Bottleneck: Menunjukkan method atau fungsi spesifik yang membutuhkan waktu komputasi terlama (misalnya algoritma looping yang tidak efisien).
    - Mendeteksi Memory Leak: Menunjukkan object yang menumpuk di memori dan tidak dibersihkan oleh Garbage Collector, yang pada akhirnya bisa menyebabkan OutOfMemoryError.
3. Efektivitas IntelliJ Profiler dalam menganalisis bottleneck
   - Ya, IntelliJ Profiler sangat efektif. Keunggulan utamanya adalah integrasinya yang mulus dengan lingkungan pengembangan (IDE). Alih-alih menggunakan tools eksternal yang terpisah, Anda dapat merekam performa aplikasi lokal dan langsung melompat dari hasil analisis visual (seperti Flame Graph atau Call Tree) menuju ke baris kode spesifik yang bermasalah hanya dengan satu klik.
4. Tantangan utama dan cara mengatasinya
    - Tantangan: Lingkungan lokal (development) jarang sekali memiliki spesifikasi infrastruktur atau volume data yang sama persis dengan lingkungan production. Selain itu, membaca data profiling yang masif bisa sangat membingungkan.
    - Solusi: Selalu gunakan dataset pengujian yang realistis (jangan gunakan database kosong atau hanya berisi 10 data). Saat membaca hasil profiling, jangan mencoba memperbaiki semuanya; gunakan aturan Pareto (80/20) dan fokuslah hanya pada method yang memakan 80% dari total waktu eksekusi (biasanya berada di puncak Flame Graph).
5. Manfaat utama menggunakan IntelliJ Profiler
    - Feedback Loop yang Cepat: Pengembang dapat menulis kode, menjalankan profiler, dan melihat dampaknya secara real-time tanpa perlu meninggalkan IDE.
    - Visualisasi Intuitif: Menyediakan Flame Graph dan metrik alokasi memori yang mudah dibaca.
    - Fitur Komparasi: Memungkinkan Anda untuk mengambil snapshot performa sebelum kode diperbaiki, lalu membandingkannya dengan snapshot setelah diperbaiki untuk memvalidasi apakah optimasi berhasil.
6. Menangani inkonsistensi antara hasil JMeter dan IntelliJ Profiler
    - Inkonsistensi adalah hal yang wajar karena keduanya mengukur hal yang berbeda. JMeter mengukur waktu dari ujung ke ujung (End-to-End), termasuk latensi jaringan, waktu tunggu database, dan antrean web server. Profiler murni mengukur waktu eksekusi kode di dalam JVM.
    - Jika JMeter lambat tapi Profiler menunjukkan kode berjalan cepat: Masalahnya hampir pasti bukan pada kode Java. Titik lemahnya ada di infrastruktur eksternal, seperti koneksi jaringan yang sempit, query database yang lambat atau terkunci (locking), atau masalah konfigurasi pada server (misalnya Tomcat/Nginx).
7. Strategi optimasi dan menjaga fungsionalitas aplikasi
    - Strategi Optimasi: Setelah melihat hasil profiling, optimasi biasanya berkisar pada: menerapkan Caching (seperti Redis) untuk data yang jarang berubah, memperbaiki query database (misalnya mengatasi N+1 Query Problem menggunakan JOIN), atau mengubah proses yang berat menjadi Asynchronous.
    - Menjaga Fungsionalitas: Satu-satunya cara memastikan optimasi performa tidak merusak fitur aplikasi adalah dengan Automated Testing.
