<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [



  { "en": "Prioritas utama dalam bekerja?", "id": "Pekerjaan selesai tepat waktu, hasil bagus." },
  { "en": "Menghadapi rekan kerja sulit?", "id": "Ajak diskusi, cari solusi bersama." },
  { "en": "Ada tugas mendadak, bagaimana sikapmu?", "id": "Tetap tenang, kerjakan sesuai prioritas." },
  { "en": "Bagaimana cara Anda memotivasi tim?", "id": "Beri contoh, apresiasi, dan dukungan." },
  { "en": "Jika terjadi kesalahan, apa tindakanmu?", "id": "Akui kesalahan, perbaiki, dan belajar." },
  { "en": "Bagaimana Anda mengelola waktu kerja?", "id": "Buat skala prioritas dan target harian." },
  { "en": "Pendapat Anda ditolak atasan?", "id": "Hargai keputusan, tawarkan data pendukung." },
  { "en": "Bagaimana cara menjaga integritas?", "id": "Jujur, konsisten antara kata dan perbuatan." },
  { "en": "Apa arti pelayanan publik bagimu?", "id": "Melayani masyarakat dengan sepenuh hati." },
  { "en": "Menghadapi perubahan di tempat kerja?", "id": "Adaptif, proaktif, dan berpikir positif." },
  { "en": "Bagaimana cara mengembangkan diri?", "id": "Terus belajar, ikuti pelatihan, evaluasi." },
  { "en": "Saat tim konflik, apa peranmu?", "id": "Menjadi penengah, cari akar masalah." },
  { "en": "Bagaimana Anda mengambil keputusan sulit?", "id": "Analisis data, pertimbangkan risiko, konsultasi." },
  { "en": "Target tim tidak tercapai?", "id": "Evaluasi kinerja, cari penyebab, perbaiki." },
  { "en": "Rekan kerja minta bantuan?", "id": "Bantu semampunya tanpa tunda pekerjaan utama." },
  { "en": "Bagaimana membangun kerjasama tim efektif?", "id": "Komunikasi terbuka, saling percaya, tujuan sama." },
  { "en": "Atasan memberi kritik keras?", "id": "Terima sebagai masukan, introspeksi diri." },
  { "en": "Bagaimana menghadapi beban kerja tinggi?", "id": "Fokus, delegasikan jika mungkin, istirahat." },
  { "en": "Pentingnya komunikasi dalam kerja?", "id": "Menghindari salah paham, memperlancar koordinasi." },
  { "en": "Bagaimana cara berorientasi pada hasil?", "id": "Fokus pada target, ukur kemajuan." },
  { "en": "Apa yang Anda lakukan saat bosan?", "id": "Cari tantangan baru, evaluasi tujuan." },
  { "en": "Bagaimana menangani keluhan pelanggan?", "id": "Dengarkan, tunjukkan empati, tawarkan solusi." },
  { "en": "Cara Anda mengelola stres kerja?", "id": "Istirahat cukup, olahraga, hobi positif." },
  { "en": "Bagaimana Anda belajar dari kegagalan?", "id": "Analisis penyebab, jangan ulangi kesalahan." },
  { "en": "Pentingnya inovasi di tempat kerja?", "id": "Meningkatkan efisiensi dan daya saing." },
  { "en": "Bagaimana Anda mendelegasikan tugas?", "id": "Pilih orang tepat, beri instruksi jelas." },
  { "en": "Sikap terhadap peraturan perusahaan?", "id": "Patuhi dengan penuh tanggung jawab." },
  { "en": "Bagaimana menghadapi rekan yang pasif?", "id": "Ajak bicara, tanyakan kendala, dorong." },
  { "en": "Apa definisi pemimpin yang baik?", "id": "Menginspirasi, melayani, dan mengembangkan tim." },
  { "en": "Bagaimana cara memberi umpan balik?", "id": "Spesifik, objektif, dan konstruktif." },
  { "en": "Menghadapi deadline yang sangat ketat?", "id": "Fokus penuh, kerja efisien, lembur." },
  { "en": "Bagaimana Anda membangun jaringan profesional?", "id": "Aktif berinteraksi, jaga hubungan baik." },
  { "en": "Pentingnya etika dalam bekerja?", "id": "Membangun kepercayaan dan reputasi baik." },
  { "en": "Bagaimana Anda mengukur keberhasilan?", "id": "Pencapaian target dan dampak positif." },
  { "en": "Rekan kerja menyebarkan gosip?", "id": "Tidak ikut campur, fokus pada pekerjaan." },
  { "en": "Bagaimana cara berpikir kreatif?", "id": "Lihat dari sudut pandang berbeda." },
  { "en": "Bagaimana Anda menangani informasi rahasia?", "id": "Jaga kerahasiaan sesuai prosedur berlaku." },
  { "en": "Apa yang memotivasi Anda bekerja?", "id": "Kontribusi, pengembangan diri, hasil terbaik." },
  { "en": "Bagaimana menghadapi kegagalan tim?", "id": "Ambil tanggung jawab, jangan saling menyalahkan." },
  { "en": "Pentingnya mengelola emosi di kerja?", "id": "Menjaga profesionalisme dan hubungan baik." },
  { "en": "Bagaimana cara bernegosiasi efektif?", "id": "Pahami tujuan, siapkan data, cari win-win." },
  { "en": "Sikap Anda terhadap teknologi baru?", "id": "Pelajari dan manfaatkan untuk efisiensi." },
  { "en": "Bagaimana Anda mengatasi rasa tidak percaya diri?", "id": "Fokus pada kelebihan, terus belajar." },
  { "en": "Pentingnya perencanaan dalam proyek?", "id": "Mengurangi risiko, memastikan tujuan tercapai." },
  { "en": "Bagaimana menghadapi kritik dari bawahan?", "id": "Dengarkan dengan terbuka, hargai masukan." },
  { "en": "Cara Anda menjaga komitmen?", "id": "Selalu tepati janji dan tanggung jawab." },
  { "en": "Bagaimana cara mengelola konflik kepentingan?", "id": "Prioritaskan kepentingan organisasi secara transparan." },
  { "en": "Pentingnya orientasi pada detail?", "id": "Menghindari kesalahan, memastikan kualitas hasil." },
  { "en": "Bagaimana Anda belajar hal baru?", "id": "Membaca, bertanya, mencoba, dan praktik." },
  { "en": "Sikap Anda pada instruksi atasan?", "id": "Laksanakan dengan baik dan penuh tanggungjawab." },
  { "en": "Bagaimana cara tetap produktif?", "id": "Buat jadwal kerja, hindari distraksi." },
  { "en": "Pentingnya kesabaran di tempat kerja?", "id": "Menghadapi tekanan dan proses panjang." },
  { "en": "Bagaimana Anda memprioritaskan banyak tugas?", "id": "Urutkan berdasarkan urgensi dan dampaknya." },
  { "en": "Cara Anda membangun kepercayaan atasan?", "id": "Kerja baik, jujur, dan proaktif." },
  { "en": "Bagaimana menghadapi ambiguitas dalam tugas?", "id": "Bertanya untuk klarifikasi, proaktif mencari info." },
  { "en": "Pentingnya beradaptasi dengan budaya perusahaan?", "id": "Memperlancar kerjasama dan kinerja tim." },
  { "en": "Bagaimana Anda memberikan apresiasi ke tim?", "id": "Ucapkan terima kasih, beri pujian tulus." },
  { "en": "Sikap Anda terhadap kegagalan orang lain?", "id": "Bantu, beri dukungan, jangan menghakimi." },
  { "en": "Bagaimana Anda menjaga semangat kerja?", "id": "Ingat tujuan, rayakan pencapaian kecil." },
  { "en": "Pentingnya proaktif dalam bekerja?", "id": "Inisiatif selesaikan masalah sebelum diminta." },
  { "en": "Cara Anda menyampaikan ide baru?", "id": "Sampaikan dengan data dan argumen kuat." },
  { "en": "Bagaimana Anda menangani tekanan target?", "id": "Fokus pada proses, pecah jadi target kecil." },
  { "en": "Pentingnya disiplin waktu untuk Anda?", "id": "Menghargai waktu sendiri dan orang lain." },
  { "en": "Bagaimana menghadapi rekan yang tidak kooperatif?", "id": "Cari tahu alasan, komunikasikan baik-baik." },
  { "en": "Cara Anda menerima umpan balik negatif?", "id": "Jadikan sebagai bahan untuk perbaikan." },
  { "en": "Bagaimana Anda memastikan kualitas pekerjaan?", "id": "Periksa kembali, minta masukan rekan." },
  { "en": "Pentingnya memiliki visi dalam bekerja?", "id": "Memberi arah dan motivasi jangka panjang." },
  { "en": "Bagaimana Anda mengatasi perbedaan pendapat?", "id": "Cari titik temu, hargai pandangan lain." },
  { "en": "Sikap Anda jika ide dicuri?", "id": "Bicarakan baik-baik, tunjukkan bukti." },
  { "en": "Bagaimana Anda belajar dari senior?", "id": "Amati, bertanya, dan minta bimbingan." },
  { "en": "Pentingnya loyalitas pada perusahaan?", "id": "Menjaga nama baik, mendukung tujuan bersama." },
  { "en": "Bagaimana Anda menangani perubahan mendadak?", "id": "Tetap fleksibel, segera sesuaikan rencana." },
  { "en": "Cara Anda mengatasi kebosanan rutin?", "id": "Cari cara baru, tingkatkan efisiensi." },
  { "en": "Bagaimana Anda mengelola ekspektasi atasan?", "id": "Komunikasikan progres, klarifikasi jika perlu." },
  { "en": "Pentingnya kemampuan mendengar yang baik?", "id": "Memahami kebutuhan, menghindari salah komunikasi." },
  { "en": "Bagaimana Anda menyelesaikan konflik antartim?", "id": "Fasilitasi pertemuan, cari solusi bersama." },
  { "en": "Sikap Anda pada kesuksesan rekan?", "id": "Ikut senang, jadikan sebagai inspirasi." },
  { "en": "Bagaimana Anda membangun hubungan baik?", "id": "Saling menghormati, bantu, dan ramah." },
  { "en": "Pentingnya manajemen risiko dalam proyek?", "id": "Mengantisipasi masalah, menyiapkan solusi cadangan." },
  { "en": "Bagaimana cara Anda tetap relevan?", "id": "Terus belajar, ikuti tren industri." },
  { "en": "Sikap Anda pada pekerjaan monoton?", "id": "Kerjakan dengan teliti, cari inovasi." },
  { "en": "Bagaimana Anda meminta bantuan?", "id": "Jelaskan masalahnya, hargai waktu mereka." },
  { "en": "Pentingnya optimisme di tempat kerja?", "id": "Membangun suasana positif dan produktif." },
  { "en": "Bagaimana Anda menangani kegagalan presentasi?", "id": "Evaluasi kekurangan, perbaiki untuk selanjutnya." },
  { "en": "Cara Anda menjaga fokus saat rapat?", "id": "Catat poin penting, aktif bertanya." },
  { "en": "Bagaimana Anda memandang persaingan sehat?", "id": "Mendorong untuk jadi lebih baik." },
  { "en": "Pentingnya menepati janji pada klien?", "id": "Membangun kepercayaan dan hubungan jangka panjang." },
  { "en": "Bagaimana Anda menghadapi ketidakpastian?", "id": "Fokus pada yang bisa dikontrol." },
  { "en": "Sikap Anda pada keragaman tim?", "id": "Hargai perbedaan, manfaatkan sebagai kekuatan." },
  { "en": "Bagaimana Anda mengakhiri hari kerja?", "id": "Evaluasi pekerjaan, siapkan untuk besok." },
  { "en": "Pentingnya inisiatif dalam karir?", "id": "Membuka peluang dan percepat pertumbuhan." },
  { "en": "Bagaimana Anda mengelola rapat efektif?", "id": "Buat agenda, batasi waktu, simpulkan." },
  { "en": "Sikap Anda jika tidak dihargai?", "id": "Tetap profesional, fokus pada kinerja." },
  { "en": "Bagaimana Anda memotivasi diri sendiri?", "id": "Tetapkan tujuan, beri hadiah diri." },
  { "en": "Pentingnya kecerdasan emosional bagi pemimpin?", "id": "Memahami dan mengelola emosi tim." },
  { "en": "Bagaimana Anda mengatasiwriter's block?", "id": "Istirahat sejenak, cari inspirasi baru." },
  { "en": "Cara Anda menolak permintaan halus?", "id": "Berikan alasan logis, tawarkan alternatif." },
  { "en": "Bagaimana Anda membangun personal branding?", "id": "Tunjukkan keahlian, konsisten, dan berintegritas." },
  { "en": "Pentingnya menjadi pendengar yang aktif?", "id": "Memahami pesan sepenuhnya, menunjukkan respek." },
  { "en": "Bagaimana Anda menangani proyek gagal?", "id": "Pelajari penyebabnya, jangan ulangi kesalahan." },
  { "en": "Bagaimana hadapi tim yang resisten?", "id": "Jelaskan manfaatnya, libatkan dalam proses." },
  { "en": "Pentingnya mengakui kesalahan di depan tim?", "id": "Membangun kepercayaan dan budaya jujur." },
  { "en": "Cara Anda menjaga objektivitas penilaian?", "id": "Berdasarkan data kinerja, bukan personal." },
  { "en": "Menghadapi rekan yang lebih senior?", "id": "Hormat, dengarkan pengalaman, tetap profesional." },
  { "en": "Bagaimana Anda menciptakan lingkungan kerja inklusif?", "id": "Hargai setiap pendapat, tidak membeda-bedakan." },
  { "en": "Sikap terhadap target yang mustahil?", "id": "Diskusikan dengan atasan, usulkan target realistis." },
  { "en": "Bagaimana Anda menyampaikan berita buruk?", "id": "Langsung, jujur, dan berikan solusi." },
  { "en": "Pentingnya membangun relasi antar departemen?", "id": "Memperlancar alur kerja dan koordinasi." },
  { "en": "Cara Anda mengelola sumber daya terbatas?", "id": "Optimalkan penggunaan, cari alternatif efisien." },
  { "en": "Bagaimana Anda merespons kegagalan bawahan?", "id": "Beri bimbingan, jangan langsung menyalahkan." },
  { "en": "Sikap Anda pada aturan yang usang?", "id": "Usulkan perbaikan dengan argumen logis." },
  { "en": "Bagaimana cara Anda memelihara etos kerja?", "id": "Disiplin, bertanggung jawab, dan komitmen." },
  { "en": "Pentingnya mentoring bagi anggota tim?", "id": "Mempercepat pengembangan skill dan karir." },
  { "en": "Bagaimana Anda menangani proyek multi-tugas?", "id": "Buat rencana detail, bagi jadi sub-tugas." },
  { "en": "Cara Anda membangun budaya saling menghargai?", "id": "Mulai dari diri sendiri, beri contoh." },
  { "en": "Menghadapi pelanggan yang sangat marah?", "id": "Tetap tenang, dengarkan, tunjukkan empati." },
  { "en": "Bagaimana Anda memastikan tim paham tujuan?", "id": "Komunikasikan berulang kali dengan jelas." },
  { "en": "Pentingnya keseimbangan kerja dan hidup?", "id": "Menjaga kesehatan mental dan produktivitas." },
  { "en": "Bagaimana Anda menghadapi ambiguitas peran?", "id": "Proaktif meminta kejelasan dari atasan." },
  { "en": "Cara Anda mengelola rapat agar efektif?", "id": "Punya agenda jelas, batasi durasi." },
  { "en": "Bagaimana Anda mendorong tim berinovasi?", "id": "Beri ruang untuk bereksperimen, hargai ide." },
  { "en": "Pentingnya kecerdasan budaya di kerja?", "id": "Memahami dan menghargai latar belakang berbeda." },
  { "en": "Bagaimana Anda mengatasi penundaan proyek?", "id": "Identifikasi penyebab, susun ulang jadwal." },
  { "en": "Cara Anda memberi masukan pada atasan?", "id": "Pilih waktu tepat, sampaikan secara sopan." },
  { "en": "Sikap Anda jika diminta berbohong?", "id": "Tolak dengan tegas dan jelaskan alasannya." },
  { "en": "Bagaimana Anda mengelola ekspektasi tim?", "id": "Tetapkan tujuan yang jelas dan realistis." },
  { "en": "Pentingnya ketegasan dalam memimpin?", "id": "Untuk mengambil keputusan dan menjaga disiplin." },
  { "en": "Cara Anda menghadapi politik kantor?", "id": "Tetap netral, fokus pada kinerja." },
  { "en": "Bagaimana Anda membangun kepercayaan tim?", "id": "Konsisten, transparan, dan dapat diandalkan." },
  { "en": "Pentingnya kemampuan presentasi yang baik?", "id": "Menyampaikan ide secara efektif dan persuasif." },
  { "en": "Bagaimana Anda menangani tugas repetitif?", "id": "Cari cara otomatisasi, tetap teliti." },
  { "en": "Cara Anda menjaga kerahasiaan informasi?", "id": "Patuhi kebijakan, jangan bagikan sembarangan." },
  { "en": "Bagaimana Anda beradaptasi dengan atasan baru?", "id": "Pahami gaya kerjanya, tunjukkan inisiatif." },
  { "en": "Pentingnya manajemen waktu dalam tim?", "id": "Memastikan semua target tercapai bersama." },
  { "en": "Bagaimana Anda menangani kritik publik?", "id": "Terima sebagai masukan, lakukan perbaikan." },
  { "en": "Cara Anda memecahkan masalah kompleks?", "id": "Urai masalah, analisis, cari alternatif." },
  { "en": "Bagaimana Anda merayakan kesuksesan tim?", "id": "Apresiasi kontribusi setiap anggota tim." },
  { "en": "Pentingnya berpikir strategis untuk manajer?", "id": "Melihat gambaran besar, merencanakan masa depan." },
  { "en": "Bagaimana Anda menangani tekanan dari atas?", "id": "Kelola ekspektasi, komunikasikan kendala." },
  { "en": "Cara Anda menjaga hubungan baik dengan mantan rekan?", "id": "Jaga komunikasi, tetap saling mendukung." },
  { "en": "Bagaimana Anda memprioritaskan layanan pelanggan?", "id": "Kepuasan pelanggan adalah tujuan utama." },
  { "en": "Pentingnya delegasi tugas yang efektif?", "id": "Fokus pada prioritas, kembangkan tim." },
  { "en": "Bagaimana Anda menghadapi rekan yang iri?", "id": "Tetap profesional, jangan terpancing emosi." },
  { "en": "Cara Anda memastikan kepatuhan tim?", "id": "Berikan contoh, jelaskan konsekuensi pelanggaran." },
  { "en": "Bagaimana Anda mengelola konflik jadwal?", "id": "Cari kompromi, prioritaskan yang terpenting." },
  { "en": "Pentingnya empati dalam kepemimpinan?", "id": "Memahami dan peduli pada kondisi tim." },
  { "en": "Bagaimana Anda menginspirasi orang lain?", "id": "Melalui visi, integritas, dan tindakan nyata." },
  { "en": "Cara Anda menangani rumor negatif?", "id": "Berikan klarifikasi resmi dengan data." },
  { "en": "Bagaimana Anda belajar dari kesuksesan?", "id": "Analisis faktor kunci, replikasi strateginya." },
  { "en": "Pentingnya fleksibilitas di lingkungan kerja?", "id": "Cepat beradaptasi dengan segala perubahan." },
  { "en": "Bagaimana Anda menjaga data tetap aman?", "id": "Gunakan password kuat, ikuti protokol." },
  { "en": "Cara Anda menangani permintaan tidak realistis?", "id": "Komunikasikan batasan, tawarkan solusi alternatif." },
  { "en": "Bagaimana Anda membangun kredibilitas diri?", "id": "Tunjukkan kompetensi, jujur, dan konsisten." },
  { "en": "Pentingnya kemampuan persuasi bagi manajer?", "id": "Meyakinkan tim untuk mencapai tujuan." },
  { "en": "Bagaimana Anda menangani perubahan prioritas?", "id": "Segera sesuaikan rencana kerja tim." },
  { "en": "Cara Anda mengatasi demotivasi tim?", "id": "Cari penyebabnya, berikan dukungan moral." },
  { "en": "Bagaimana Anda memastikan semua didengar?", "id": "Beri kesempatan bicara, jangan interupsi." },
  { "en": "Pentingnya jaringan internal yang kuat?", "id": "Memudahkan koordinasi dan dukungan lintas fungsi." },
  { "en": "Bagaimana Anda mengelola anggaran proyek?", "id": "Rencanakan cermat, pantau pengeluaran, efisien." },
  { "en": "Cara Anda menghadapi anggota tim toksik?", "id": "Beri teguran, bimbingan, jika perlu eskalasi." },
  { "en": "Bagaimana Anda menjaga konsistensi kinerja?", "id": "Jaga disiplin, evaluasi rutin, perbaiki." },
  { "en": "Pentingnya berpikir kritis dalam bekerja?", "id": "Mengevaluasi informasi sebelum mengambil keputusan." },
  { "en": "Bagaimana Anda memberi tugas pada tim?", "id": "Sesuaikan dengan keahlian dan beban kerja." },
  { "en": "Cara Anda mengatasi gangguan di kerja?", "id": "Buat batasan, gunakan teknik fokus." },
  { "en": "Bagaimana Anda melihat tantangan kerja?", "id": "Sebagai peluang untuk belajar dan bertumbuh." },
  { "en": "Pentingnya umpan balik 360 derajat?", "id": "Mendapat masukan dari berbagai sudut pandang." },
  { "en": "Bagaimana Anda mengelola rapat virtual?", "id": "Siapkan materi, pastikan koneksi, libatkan peserta." },
  { "en": "Cara Anda membangun budaya belajar?", "id": "Dorong berbagi pengetahuan, sediakan sumber belajar." },
  { "en": "Bagaimana Anda menangani situasi krisis?", "id": "Tetap tenang, bentuk tim, komunikasikan." },
  { "en": "Pentingnya ketahanan mental (resilience)?", "id": "Cepat bangkit dari kegagalan dan tekanan." },
  { "en": "Bagaimana Anda memastikan transparansi kerja?", "id": "Bagikan informasi relevan secara terbuka." },
  { "en": "Cara Anda mengatasi perbedaan generasi?", "id": "Pahami karakteristik, cari cara komunikasi efektif." },
  { "en": "Bagaimana Anda memotivasi di masa sulit?", "id": "Tunjukkan empati, fokus pada tujuan bersama." },
  { "en": "Pentingnya orientasi pada pelanggan internal?", "id": "Memperlancar proses kerja antar departemen." },
  { "en": "Bagaimana Anda mengelola perubahan besar?", "id": "Komunikasikan visi, kelola resistensi, dampingi." },
  { "en": "Cara Anda menangani kesalahan berulang?", "id": "Cari akar masalah, perbaiki sistemnya." },
  { "en": "Bagaimana Anda mempromosikan ide Anda?", "id": "Gunakan data, jelaskan manfaat, cari pendukung." },
  { "en": "Pentingnya memiliki mentor dalam karir?", "id": "Memberi arahan, nasihat, dan wawasan." },
  { "en": "Bagaimana Anda menghadapi situasi etis sulit?", "id": "Pegang teguh prinsip, konsultasi atasan." },
  { "en": "Cara Anda memastikan pesan tersampaikan?", "id": "Minta umpan balik, gunakan contoh." },
  { "en": "Bagaimana Anda membangun otonomi tim?", "id": "Beri kepercayaan, delegasikan wewenang, dukung." },
  { "en": "Pentingnya kemampuan negosiasi untuk manajer?", "id": "Mencapai kesepakatan yang menguntungkan semua." },
  { "en": "Bagaimana Anda menjaga semangat tim?", "id": "Rayakan pencapaian, bangun lingkungan positif." },
  { "en": "Cara Anda menangani konflik personal?", "id": "Fasilitasi mediasi, fokus pada solusi." },
  { "en": "Bagaimana Anda mengelola informasi berlebih?", "id": "Filter informasi, fokus pada yang relevan." },
  { "en": "Pentingnya kepemimpinan yang melayani?", "id": "Prioritaskan kebutuhan tim, bantu mereka sukses." },
  { "en": "Bagaimana Anda mengelola perubahan teknologi?", "id": "Pelajari dampaknya, siapkan pelatihan tim." },
  { "en": "Cara Anda mengatasi sindrom penipu?", "id": "Fokus pada fakta, akui pencapaian." },
  { "en": "Bagaimana Anda memastikan semua tugas selesai?", "id": "Gunakan sistem pelacakan, lakukan follow-up." },
  { "en": "Pentingnya pengambilan keputusan berbasis data?", "id": "Mengurangi bias, meningkatkan akurasi keputusan." },
  { "en": "Bagaimana Anda menghadapi target penjualan?", "id": "Buat strategi, pantau progres, motivasi." },
  { "en": "Cara Anda mengelola harapan klien?", "id": "Komunikasikan dengan jelas apa yang mungkin." },
  { "en": "Bagaimana Anda membangun tim dari awal?", "id": "Pilih orang tepat, tetapkan visi bersama." },
  { "en": "Pentingnya manajemen konflik yang baik?", "id": "Mencegah masalah besar, menjaga harmoni." },
  { "en": "Bagaimana Anda mengatasi burnout?", "id": "Kenali gejalanya, ambil waktu istirahat." },
  { "en": "Cara Anda mendorong akuntabilitas tim?", "id": "Tetapkan ekspektasi jelas, evaluasi hasil." },
  { "en": "Bagaimana Anda menjaga budaya perusahaan?", "id": "Rekrut orang sesuai, jalankan nilainya." },
  { "en": "Pentingnya menjadi role model?", "id": "Tindakan lebih kuat dari kata-kata." },
  { "en": "Bagaimana Anda mengelola rapat lintas fungsional?", "id": "Pastikan semua pihak punya tujuan sama." },
  { "en": "Bagaimana cara Anda membangun otoritas?", "id": "Bukan dengan paksaan, tapi dengan kompetensi." },
  { "en": "Pentingnya memahami bisnis perusahaan?", "id": "Untuk membuat keputusan yang lebih baik." },
  { "en": "Menghadapi rekan yang suka mengeluh?", "id": "Dengarkan sebentar, ajak fokus ke solusi." },
  { "en": "Bagaimana Anda memvalidasi sebuah ide?", "id": "Uji dengan data, minta masukan ahli." },
  { "en": "Cara Anda menjaga moral tim tinggi?", "id": "Ciptakan lingkungan kerja yang positif." },
  { "en": "Bagaimana sikapmu pada kegagalan pribadi?", "id": "Jadikan pelajaran berharga, bangkit lagi." },
  { "en": "Pentingnya networking bagi seorang manajer?", "id": "Membuka pintu peluang dan informasi." },
  { "en": "Bagaimana Anda menangani ambiguitas informasi?", "id": "Cari kejelasan, jangan membuat asumsi." },
  { "en": "Cara Anda memimpin rapat yang alot?", "id": "Fokus pada agenda, mediasi perbedaan." },
  { "en": "Bagaimana Anda memotivasi tim yang lelah?", "id": "Berikan apresiasi, ingatkan tujuan akhir." },
  { "en": "Sikap terhadap anggota tim berkinerja buruk?", "id": "Beri bimbingan, tawarkan bantuan pelatihan." },
  { "en": "Pentingnya manajemen ekspektasi ke atas?", "id": "Menghindari kekecewaan, menjaga kepercayaan." },
  { "en": "Bagaimana Anda menangani proyek warisan?", "id": "Pahami sejarahnya, optimalkan prosesnya." },
  { "en": "Cara Anda mendorong budaya feedback?", "id": "Minta masukan, berikan contoh, terima kritik." },
  { "en": "Bagaimana Anda memastikan komunikasi efektif?", "id": "Gunakan bahasa sederhana, pastikan pemahaman." },
  { "en": "Pentingnya ketenangan dalam situasi krisis?", "id": "Untuk berpikir jernih dan mengambil keputusan." },
  { "en": "Bagaimana Anda menghadapi perubahan kepemimpinan?", "id": "Adaptif, tunjukkan dukungan, tetap profesional." },
  { "en": "Cara Anda mengelola konflik antar bawahan?", "id": "Dengarkan kedua sisi, fasilitasi dialog." },
  { "en": "Bagaimana Anda membangun tim yang solid?", "id": "Rekrut yang tepat, bangun kepercayaan." },
  { "en": "Pentingnya kemampuan problem solving?", "id": "Mengatasi tantangan, menjaga kelancaran kerja." },
  { "en": "Bagaimana Anda menolak permintaan atasan?", "id": "Jelaskan dampaknya, tawarkan solusi lain." },
  { "en": "Cara Anda menjaga hubungan dengan klien?", "id": "Komunikasi proaktif, penuhi janji, responsif." },
  { "en": "Bagaimana Anda mengembangkan bawahan Anda?", "id": "Identifikasi potensi, berikan tantangan baru." },
  { "en": "Pentingnya kesadaran diri bagi pemimpin?", "id": "Memahami kekuatan dan kelemahan diri." },
  { "en": "Bagaimana Anda menangani anggota tim pasif?", "id": "Berikan tanggung jawab, libatkan langsung." },
  { "en": "Cara Anda memastikan proyek tepat anggaran?", "id": "Monitor pengeluaran, cari efisiensi biaya." },
  { "en": "Bagaimana Anda menjaga integritas data?", "id": "Verifikasi sumber, pastikan akurasi informasi." },
  { "en": "Pentingnya kemampuan coaching bagi manajer?", "id": "Membantu tim mencapai potensi maksimalnya." },
  { "en": "Bagaimana Anda menghadapi birokrasi berbelit?", "id": "Pahami alur, bangun relasi, bersabar." },
  { "en": "Cara Anda mengatasi perfeksionisme berlebihan?", "id": "Fokus pada kemajuan, bukan kesempurnaan." },
  { "en": "Bagaimana Anda menanamkan nilai perusahaan?", "id": "Jadilah contoh, integrasikan dalam pekerjaan." },
  { "en": "Pentingnya memahami kebutuhan pelanggan?", "id": "Untuk memberikan layanan yang memuaskan." },
  { "en": "Bagaimana Anda menangani kegagalan sistem?", "id": "Aktifkan rencana darurat, komunikasikan masalah." },
  { "en": "Cara Anda membangun budaya kerja inovatif?", "id": "Beri kebebasan mencoba, jangan hukum kegagalan." },
  { "en": "Bagaimana Anda menghadapi tekanan media sosial?", "id": "Jaga sikap profesional, jangan reaktif." },
  { "en": "Pentingnya kemampuan visualisasi data?", "id": "Memudahkan pemahaman informasi yang kompleks." },
  { "en": "Bagaimana Anda mengatasi kebuntuan negosiasi?", "id": "Cari alternatif, fokus pada kepentingan bersama." },
  { "en": "Cara Anda mengelola tim jarak jauh?", "id": "Komunikasi rutin, gunakan teknologi, percaya." },
  { "en": "Bagaimana Anda memprioritaskan pengembangan diri?", "id": "Alokasikan waktu khusus untuk belajar." },
  { "en": "Pentingnya berpikir analitis dalam kerja?", "id": "Memecah masalah menjadi bagian lebih kecil." },
  { "en": "Bagaimana Anda menangani permintaan di luar job desk?", "id": "Evaluasi urgensi, diskusikan dengan atasan." },
  { "en": "Cara Anda menjaga semangat kompetisi sehat?", "id": "Fokus pada pertumbuhan bersama, bukan individu." },
  { "en": "Bagaimana Anda membangun kepercayaan publik?", "id": "Transparan, akuntabel, dan berintegritas." },
  { "en": "Pentingnya memiliki rencana kontingensi?", "id": "Siap menghadapi skenario terburuk." },
  { "en": "Bagaimana Anda menghadapi bawahan yang lebih pintar?", "id": "Manfaatkan keahliannya, jangan merasa terancam." },
  { "en": "Cara Anda memastikan kualitas layanan konsisten?", "id": "Buat standar operasional, lakukan audit." },
  { "en": "Bagaimana Anda mempromosikan kerja sama lintas tim?", "id": "Buat proyek bersama, fasilitasi komunikasi." },
  { "en": "Pentingnya kesadaran politik di kantor?", "id": "Memahami dinamika kekuasaan secara sehat." },
  { "en": "Bagaimana Anda menangani kesalahan fatal?", "id": "Ambil tanggung jawab, lakukan mitigasi kerusakan." },
  { "en": "Cara Anda menyeimbangkan target jangka pendek & panjang?", "id": "Alokasikan sumber daya secara proporsional." },
  { "en": "Bagaimana Anda mengelola karyawan bermasalah?", "id": "Lakukan pembinaan, dokumentasikan, tindak tegas." },
  { "en": "Pentingnya kemampuan menulis laporan yang baik?", "id": "Menyajikan informasi secara jelas dan ringkas." },
  { "en": "Bagaimana Anda menghadapi ketidakadilan di kerja?", "id": "Kumpulkan bukti, laporkan ke saluran tepat." },
  { "en": "Cara Anda mendorong kemandirian tim?", "id": "Berikan kepercayaan dan wewenang memutuskan." },
  { "en": "Bagaimana Anda memastikan rapat tidak sia-sia?", "id": "Buat tujuan jelas, akhiri dengan kesimpulan." },
  { "en": "Pentingnya pemahaman finansial bagi manajer?", "id": "Mengelola anggaran, memahami dampak keputusan." },
  { "en": "Bagaimana Anda mengatasi culture shock kerja?", "id": "Amati, pelajari, dan beradaptasi perlahan." },
  { "en": "Cara Anda mengelola konflik nilai pribadi?", "id": "Pegang teguh prinsip, cari jalan tengah." },
  { "en": "Bagaimana Anda memotivasi tanpa bonus uang?", "id": "Pujian, tanggung jawab lebih, kesempatan belajar." },
  { "en": "Pentingnya self-awareness dalam kepemimpinan?", "id": "Kenali pemicu emosi dan gaya komunikasi." },
  { "en": "Bagaimana Anda menangani permintaan tidak etis?", "id": "Tolak dengan sopan, jelaskan dasar aturan." },
  { "en": "Cara Anda menjaga kerahasiaan tim?", "id": "Jangan diskusikan masalah personal tim." },
  { "en": "Bagaimana Anda membangun visi untuk tim?", "id": "Libatkan tim, buat tujuan menginspirasi." },
  { "en": "Pentingnya storytelling bagi seorang pemimpin?", "id": "Menyampaikan visi dan nilai secara efektif." },
  { "en": "Bagaimana Anda menangani perubahan regulasi?", "id": "Segera pelajari, sosialisasikan ke tim." },
  { "en": "Cara Anda mengelola proyek dengan banyak stakeholder?", "id": "Identifikasi kepentingan, komunikasikan secara rutin." },
  { "en": "Bagaimana Anda menjaga energi tetap positif?", "id": "Fokus pada solusi, syukuri hal kecil." },
  { "en": "Pentingnya memberikan otonomi pada tim?", "id": "Meningkatkan rasa memiliki dan inovasi." },
  { "en": "Bagaimana Anda menghadapi kegagalan beruntun?", "id": "Istirahat, evaluasi strategi, coba lagi." },
  { "en": "Cara Anda memastikan proses onboarding efektif?", "id": "Siapkan materi, tunjuk mentor, evaluasi." },
  { "en": "Bagaimana Anda memimpin dengan memberi contoh?", "id": "Lakukan apa yang Anda katakan." },
  { "en": "Pentingnya kemampuan memecah masalah besar?", "id": "Agar masalah lebih mudah dikelola." },
  { "en": "Bagaimana Anda menanggapi ide gila tim?", "id": "Hargai kreativitasnya, evaluasi kelayakannya." },
  { "en": "Cara Anda membangun budaya berani bicara?", "id": "Jangan hukum kesalahan, hargai pendapat." },
  { "en": "Bagaimana Anda mengukur kepuasan kerja tim?", "id": "Survei anonim, sesi satu lawan satu." },
  { "en": "Pentingnya kemampuan presentasi di depan direksi?", "id": "Menyampaikan pesan kunci secara meyakinkan." },
  { "en": "Bagaimana Anda menangani anggota tim narsistik?", "id": "Berikan feedback spesifik, fokus pada tujuan." },
  { "en": "Cara Anda menyeimbangkan antara kecepatan dan kualitas?", "id": "Pahami prioritas, jangan korbankan standar." },
  { "en": "Bagaimana Anda menjaga hubungan dengan pemerintah?", "id": "Patuhi regulasi, jaga komunikasi baik." },
  { "en": "Pentingnya kemampuan beradaptasi di era digital?", "id": "Untuk tetap relevan dan kompetitif." },
  { "en": "Bagaimana Anda mengatasi bias dalam rekrutmen?", "id": "Gunakan panel wawancara, fokus kompetensi." },
  { "en": "Cara Anda mengelola generasi milenial?", "id": "Beri tujuan jelas, fleksibilitas, feedback." },
  { "en": "Bagaimana Anda mengelola pengetahuan tim?", "id": "Buat sistem dokumentasi yang mudah diakses." },
  { "en": "Pentingnya kecerdasan sosial di kerja?", "id": "Membangun relasi, memahami dinamika sosial." },
  { "en": "Bagaimana Anda menangani proyek yang stagnan?", "id": "Identifikasi hambatannya, cari energi baru." },
  { "en": "Cara Anda menciptakan urgensi tanpa panik?", "id": "Jelaskan dampak, fokus pada langkah nyata." },
  { "en": "Bagaimana Anda menjaga objektivitas dalam konflik?", "id": "Fokus pada fakta, bukan pada orang." },
  { "en": "Pentingnya ketangguhan (grit) dalam karir?", "id": "Bertahan hadapi kesulitan jangka panjang." },
  { "en": "Bagaimana Anda menangani perubahan visi perusahaan?", "id": "Pahami alasannya, komunikasikan ke tim." },
  { "en": "Cara Anda membangun reputasi sebagai ahli?", "id": "Berbagi pengetahuan, konsisten hasilkan kualitas." },
  { "en": "Bagaimana Anda mengelola tim yang lebih tua?", "id": "Hargai pengalaman, libatkan dalam keputusan." },
  { "en": "Pentingnya 'sense of belonging' tim?", "id": "Meningkatkan loyalitas dan kinerja kolektif." },
  { "en": "Bagaimana Anda menghadapi ketidakpastian ekonomi?", "id": "Fokus pada efisiensi, cari peluang baru." },
  { "en": "Cara Anda memisahkan urusan pribadi & kerja?", "id": "Buat batasan jelas, jaga profesionalisme." },
  { "en": "Bagaimana Anda memastikan keberlanjutan proyek?", "id": "Dokumentasikan proses, siapkan regenerasi tim." },
  { "en": "Pentingnya sikap melayani dalam kepemimpinan?", "id": "Menempatkan kebutuhan tim di atas diri." },
  { "en": "Bagaimana Anda mengelola rapat yang tidak produktif?", "id": "Interupsi sopan, kembalikan ke agenda." },
  { "en": "Cara Anda menangani anggota tim yang burnout?", "id": "Tawarkan bantuan, dorong untuk istirahat." },
  { "en": "Bagaimana Anda membangun aliansi strategis?", "id": "Cari kepentingan bersama, bangun kepercayaan." },
  { "en": "Bagaimana cara Anda menumbuhkan kepercayaan?", "id": "Jadilah konsisten, jujur, dan kompeten." },
  { "en": "Pentingnya memahami dinamika tim?", "id": "Untuk mengelola konflik dan meningkatkan sinergi." },
  { "en": "Menghadapi rekan yang menyalahkan Anda?", "id": "Tetap tenang, klarifikasi fakta, cari solusi." },
  { "en": "Bagaimana Anda mengukur efektivitas rapat?", "id": "Tercapainya tujuan, adanya tindak lanjut." },
  { "en": "Cara Anda menjaga objektivitas saat merekrut?", "id": "Fokus pada kompetensi, gunakan rubrik penilaian." },
  { "en": "Bagaimana sikapmu pada kebijakan tidak populer?", "id": "Pahami tujuannya, komunikasikan dengan baik." },
  { "en": "Pentingnya mengakui kontribusi anggota tim?", "id": "Meningkatkan motivasi dan rasa dihargai." },
  { "en": "Bagaimana Anda menangani miskomunikasi serius?", "id": "Segera klarifikasi, minta maaf jika perlu." },
  { "en": "Cara Anda mengelola proyek jangka panjang?", "id": "Bagi jadi tahapan, monitor progres rutin." },
  { "en": "Bagaimana Anda memotivasi diri saat jenuh?", "id": "Ingat kembali tujuan besar, istirahat sejenak." },
  { "en": "Sikap terhadap bawahan yang sering terlambat?", "id": "Tegur secara pribadi, cari tahu penyebabnya." },
  { "en": "Pentingnya manajemen stakeholder dalam proyek?", "id": "Menjaga dukungan, mengelola ekspektasi mereka." },
  { "en": "Bagaimana Anda menghadapi perubahan mendadak?", "id": "Tetap tenang, evaluasi dampak, sesuaikan rencana." },
  { "en": "Cara Anda mendorong budaya berbagi ilmu?", "id": "Buat sesi sharing, apresiasi yang berbagi." },
  { "en": "Bagaimana Anda memastikan semua orang setara?", "id": "Berikan kesempatan yang sama tanpa memandang." },
  { "en": "Pentingnya berpikir 'out of the box'?", "id": "Menemukan solusi kreatif dan inovatif." },
  { "en": "Bagaimana Anda menghadapi atasan micro-manager?", "id": "Bangun kepercayaan, berikan update proaktif." },
  { "en": "Cara Anda mengelola konflik antar departemen?", "id": "Fasilitasi pertemuan, cari tujuan bersama." },
  { "en": "Bagaimana Anda membangun tim yang tangguh?", "id": "Latih hadapi tantangan, bangun mental kuat." },
  { "en": "Pentingnya kemampuan bernegosiasi dengan vendor?", "id": "Mendapatkan harga dan kualitas terbaik." },
  { "en": "Bagaimana Anda menolak ajakan tidak etis?", "id": "Katakan tidak dengan tegas dan sopan." },
  { "en": "Cara Anda menjaga hubungan baik dengan pers?", "id": "Jujur, transparan, dan responsif." },
  { "en": "Bagaimana Anda mengembangkan potensi tim?", "id": "Berikan pelatihan, coaching, dan umpan balik." },
  { "en": "Pentingnya kecerdasan emosional saat negosiasi?", "id": "Membaca situasi, mengelola emosi lawan." },
  { "en": "Bagaimana Anda menangani anggota tim underperformer?", "id": "Beri feedback jelas, buat rencana perbaikan." },
  { "en": "Cara Anda memastikan proyek selesai tepat waktu?", "id": "Buat timeline realistis, monitor secara ketat." },
  { "en": "Bagaimana Anda menjaga kerahasiaan data pelanggan?", "id": "Patuhi SOP, batasi akses, enkripsi data." },
  { "en": "Pentingnya kemampuan public speaking?", "id": "Menyampaikan pesan ke banyak orang efektif." },
  { "en": "Bagaimana Anda menghadapi kegagalan program besar?", "id": "Bentuk tim investigasi, pelajari penyebabnya." },
  { "en": "Cara Anda mengatasi sindrom 'yes-man'?", "id": "Dorong debat sehat, hargai pendapat berbeda." },
  { "en": "Bagaimana Anda menanamkan budaya akuntabilitas?", "id": "Setiap orang bertanggung jawab atas tugasnya." },
  { "en": "Pentingnya memahami laporan keuangan?", "id": "Mengetahui kesehatan finansial, dasar keputusan." },
  { "en": "Bagaimana Anda menangani skandal internal?", "id": "Tangani cepat, transparan, dan sesuai aturan." },
  { "en": "Cara Anda membangun budaya organisasi positif?", "id": "Promosikan kolaborasi, apresiasi, dan hormat." },
  { "en": "Bagaimana Anda menghadapi tekanan dari publik?", "id": "Berikan informasi akurat, tunjukkan empati." },
  { "en": "Pentingnya kemampuan memimpin dengan teladan?", "id": "Tindakan Anda mencerminkan nilai perusahaan." },
  { "en": "Bagaimana Anda mengatasi kebuntuan ide tim?", "id": "Lakukan brainstorming, ganti suasana, istirahat." },
  { "en": "Cara Anda mengelola tim dengan beragam budaya?", "id": "Pahami perbedaan, ciptakan lingkungan inklusif." },
  { "en": "Bagaimana Anda memprioritaskan tugas saat krisis?", "id": "Fokus pada yang paling mendesak & berdampak." },
  { "en": "Pentingnya kemampuan menulis email profesional?", "id": "Menghindari salah paham, menjaga citra." },
  { "en": "Bagaimana Anda menangani permintaan khusus klien?", "id": "Evaluasi kelayakannya, komunikasikan dengan tim." },
  { "en": "Cara Anda menjaga agar tim tidak 'burnout'?", "id": "Jaga beban kerja, dorong cuti, apresiasi." },
  { "en": "Bagaimana Anda membangun citra pemimpin kuat?", "id": "Tegas, adil, dan punya visi jelas." },
  { "en": "Pentingnya memiliki jaringan di luar industri?", "id": "Mendapatkan perspektif baru dan wawasan." },
  { "en": "Bagaimana Anda menghadapi bawahan yang membangkang?", "id": "Ajak bicara empat mata, pahami masalahnya." },
  { "en": "Cara Anda memastikan kualitas output tim?", "id": "Tetapkan standar, lakukan review, beri masukan." },
  { "en": "Bagaimana Anda mempromosikan inisiatif baru?", "id": "Jelaskan 'mengapa'-nya, tunjukkan keuntungan." },
  { "en": "Pentingnya kesadaran akan risiko siber?", "id": "Melindungi aset data dan informasi perusahaan." },
  { "en": "Bagaimana Anda menangani kesalahan rekrutmen?", "id": "Evaluasi prosesnya, jangan salahkan individu." },
  { "en": "Cara menyeimbangkan antara inovasi dan stabilitas?", "id": "Alokasikan sumber daya untuk keduanya." },
  { "en": "Bagaimana Anda mengelola karyawan yang beracun?", "id": "Berikan peringatan, isolasi dampaknya, tindak." },
  { "en": "Pentingnya kemampuan lobi dan advokasi?", "id": "Mempengaruhi keputusan yang menguntungkan organisasi." },
  { "en": "Bagaimana Anda menghadapi ketidakpastian pasar?", "id": "Tetap fleksibel, diversifikasi, pantau tren." },
  { "en": "Cara Anda mendorong tim untuk mandiri?", "id": "Beri kepercayaan, jangan terlalu mengontrol." },
  { "en": "Bagaimana Anda memastikan keputusan tim dihormati?", "id": "Libatkan semua, komunikasikan dasar keputusannya." },
  { "en": "Pentingnya memahami regulasi pemerintah?", "id": "Memastikan kepatuhan, menghindari sanksi hukum." },
  { "en": "Bagaimana Anda mengatasi bias konfirmasi diri?", "id": "Cari data pembanding, dengarkan pendapat lain." },
  { "en": "Cara Anda mengelola ekspektasi berlebihan?", "id": "Komunikasikan realita, tawarkan hasil realistis." },
  { "en": "Bagaimana Anda memotivasi tim tanpa insentif?", "id": "Beri makna pada pekerjaan mereka." },
  { "en": "Pentingnya kepemimpinan situasional bagi manajer?", "id": "Sesuaikan gaya memimpin dengan kondisi tim." },
  { "en": "Bagaimana Anda menangani permintaan data rahasia?", "id": "Verifikasi otoritas, ikuti prosedur ketat." },
  { "en": "Cara Anda menjaga agar rapat tetap fokus?", "id": "Kembalikan diskusi ke agenda jika melenceng." },
  { "en": "Bagaimana Anda membangun visi jangka panjang?", "id": "Analisis tren, identifikasi peluang, tentukan arah." },
  { "en": "Pentingnya kemampuan memoderasi diskusi?", "id": "Memastikan semua suara didengar, capai konsensus." },
  { "en": "Bagaimana Anda menangani perubahan teknologi cepat?", "id": "Dorong budaya belajar, siapkan untuk adaptasi." },
  { "en": "Cara Anda mengelola proyek dengan dana minim?", "id": "Fokus pada prioritas, cari solusi kreatif." },
  { "en": "Bagaimana Anda menjaga semangat saat gagal?", "id": "Fokus pada pelajaran, tetap optimis." },
  { "en": "Pentingnya memberikan umpan balik yang membangun?", "id": "Membantu orang berkembang tanpa menjatuhkan." },
  { "en": "Bagaimana Anda menghadapi kegagalan negosiasi?", "id": "Evaluasi strategi, jaga hubungan baik." },
  { "en": "Cara Anda menciptakan proses kerja efisien?", "id": "Identifikasi bottleneck, otomatisasi tugas repetitif." },
  { "en": "Bagaimana Anda memimpin tim kreatif?", "id": "Beri kebebasan, lindungi dari birokrasi." },
  { "en": "Pentingnya kemampuan beradaptasi dengan atasan?", "id": "Memahami gaya kerjanya, bangun sinergi." },
  { "en": "Bagaimana Anda menanggapi kritik di media sosial?", "id": "Tanggapi secara profesional, jangan defensif." },
  { "en": "Cara Anda membangun budaya keselamatan kerja?", "id": "Jadikan prioritas, edukasi, tegakkan aturan." },
  { "en": "Bagaimana Anda mengukur ROI pelatihan?", "id": "Ukur peningkatan kinerja setelah pelatihan." },
  { "en": "Pentingnya kemampuan delegasi yang cerdas?", "id": "Memberdayakan tim, membebaskan waktu Anda." },
  { "en": "Bagaimana Anda menangani anggota tim apatis?", "id": "Cari tahu penyebabnya, coba libatkan kembali." },
  { "en": "Cara Anda menyeimbangkan antara empati dan tegas?", "id": "Pahami situasi, tapi tetap pada standar." },
  { "en": "Bagaimana Anda mengelola rumor di kantor?", "id": "Berikan informasi resmi untuk meluruskannya." },
  { "en": "Pentingnya berpikir sistemik bagi manajer?", "id": "Melihat bagaimana semua bagian terhubung." },
  { "en": "Bagaimana Anda mengatasi bias dalam keputusan?", "id": "Gunakan kerangka kerja, libatkan orang lain." },
  { "en": "Cara Anda mengelola tim lintas generasi?", "id": "Hargai perbedaan, manfaatkan kelebihan masing-masing." },
  { "en": "Bagaimana Anda menjaga momentum proyek?", "id": "Rayakan pencapaian kecil, komunikasikan progres." },
  { "en": "Pentingnya ketangguhan dalam menghadapi kritik?", "id": "Tidak mudah jatuh, fokus pada perbaikan." },
  { "en": "Bagaimana Anda menangani perubahan pasar mendadak?", "id": "Analisis cepat, putuskan langkah adaptif." },
  { "en": "Cara Anda membangun reputasi sebagai pendengar?", "id": "Fokus penuh, ajukan pertanyaan, jangan interupsi." },
  { "en": "Bagaimana Anda mengelola tim yang berkonflik?", "id": "Mediasi, cari akar masalah, fasilitasi solusi." },
  { "en": "Pentingnya 'growth mindset' bagi tim?", "id": "Percaya bahwa kemampuan bisa dikembangkan." },
  { "en": "Bagaimana Anda menghadapi tekanan untuk kompromi etika?", "id": "Tolak dengan tegas, laporkan jika perlu." },
  { "en": "Cara Anda memisahkan kritik membangun & destruktif?", "id": "Lihat niatnya, fokus pada yang membangun." },
  { "en": "Bagaimana Anda memastikan keberlanjutan tim?", "id": "Siapkan suksesor, dokumentasikan pengetahuan kunci." },
  { "en": "Pentingnya kepemimpinan yang menginspirasi?", "id": "Membuat tim bekerja melebihi ekspektasi." },
  { "en": "Bagaimana Anda mengelola rapat darurat?", "id": "Fokus pada masalah, tentukan tindakan cepat." },
  { "en": "Cara Anda menangani anggota tim yang cemas?", "id": "Dengarkan, berikan kepastian, tawarkan bantuan." },
  { "en": "Bagaimana Anda membangun kolaborasi dengan kompetitor?", "id": "Cari area kepentingan bersama yang strategis." },
  { "en": "Pentingnya manajemen energi, bukan waktu?", "id": "Bekerja saat paling produktif, istirahat." },
  { "en": "Bagaimana Anda mengatasi kegagalan inovasi?", "id": "Anggap sebagai data, pelajari, coba lagi." },
  { "en": "Cara Anda menolak permintaan tanpa menyinggung?", "id": "Jelaskan alasan logis, tawarkan alternatif." },
  { "en": "Bagaimana Anda membangun citra organisasi modern?", "id": "Adaptif pada teknologi, fleksibel, inovatif." },
  { "en": "Bagaimana Anda membangun tim dari nol?", "id": "Pilih orang tepat, satukan visi bersama." },
  { "en": "Pentingnya transparansi dalam penggajian?", "id": "Mencegah kecemburuan, membangun rasa adil." },
  { "en": "Menghadapi rekan yang sangat kompetitif?", "id": "Fokus pada kinerja sendiri, jaga sportivitas." },
  { "en": "Bagaimana Anda menyederhanakan proses rumit?", "id": "Identifikasi langkah inti, hilangkan yang tidak perlu." },
  { "en": "Cara Anda menjaga kerahasiaan saat rekrutmen?", "id": "Hanya bagikan info ke pihak berkepentingan." },
  { "en": "Bagaimana sikapmu pada kebijakan baru?", "id": "Pelajari, pahami, dan laksanakan sebaiknya." },
  { "en": "Pentingnya memiliki mentor dalam karir?", "id": "Sebagai penasihat, pembimbing, dan pendukung." },
  { "en": "Bagaimana Anda menangani misinformasi yang viral?", "id": "Keluarkan pernyataan resmi, berikan data akurat." },
  { "en": "Cara Anda mengelola proyek dengan stakeholder banyak?", "id": "Petakan kepentingan, komunikasikan secara proaktif." },
  { "en": "Bagaimana Anda tetap termotivasi setiap hari?", "id": "Ingat 'mengapa' Anda memulai pekerjaan ini." },
  { "en": "Sikap terhadap bawahan yang kritis?", "id": "Dengarkan masukannya, hargai keberaniannya berbicara." },
  { "en": "Pentingnya manajemen waktu pribadi?", "id": "Agar hidup seimbang dan tidak stres." },
  { "en": "Bagaimana Anda menghadapi perubahan prioritas mendadak?", "id": "Segera adaptasi, komunikasikan ulang ke tim." },
  { "en": "Cara Anda menciptakan budaya saling percaya?", "id": "Jadilah orang yang dapat dipercaya dulu." },
  { "en": "Bagaimana Anda memastikan layanan adil?", "id": "Terapkan standar yang sama untuk semua." },
  { "en": "Pentingnya berpikir jangka panjang?", "id": "Mengantisipasi masa depan, membangun fondasi kuat." },
  { "en": "Bagaimana Anda menghadapi atasan yang tidak kompeten?", "id": "Bantu sebisanya, fokus pada tugas Anda." },
  { "en": "Cara Anda mengelola konflik kepentingan?", "id": "Deklarasikan secara terbuka, hindari mengambil keputusan." },
  { "en": "Bagaimana Anda membangun tim yang otonom?", "id": "Beri wewenang, kepercayaan, dan sumber daya." },
  { "en": "Pentingnya kemampuan bernegosiasi gaji?", "id": "Mendapatkan kompensasi yang layak untuk Anda." },
  { "en": "Bagaimana Anda menolak permintaan tidak masuk akal?", "id": "Jelaskan batasan, tawarkan alternatif yang mungkin." },
  { "en": "Cara Anda menjaga hubungan baik dengan media?", "id": "Jadilah sumber informasi yang kredibel." },
  { "en": "Bagaimana Anda mengidentifikasi talenta di tim?", "id": "Amati kinerja, berikan tugas menantang." },
  { "en": "Pentingnya kecerdasan buatan (AI) di masa depan?", "id": "Meningkatkan efisiensi dan analisis data." },
  { "en": "Bagaimana Anda menangani anggota tim yang 'drama'?", "id": "Ajak bicara, fokus pada perilaku profesional." },
  { "en": "Cara Anda memastikan proyek sesuai spesifikasi?", "id": "Lakukan verifikasi dan validasi secara berkala." },
  { "en": "Bagaimana Anda menjaga keamanan data pribadi?", "id": "Jangan bagikan info sensitif, gunakan autentikasi." },
  { "en": "Pentingnya kemampuan memimpin rapat online?", "id": "Menjaga engagement peserta, mencapai tujuan." },
  { "en": "Bagaimana Anda menghadapi kegagalan produk?", "id": "Tarik produk, analisis penyebab, perbaiki." },
  { "en": "Cara Anda mengatasi budaya menyalahkan (blame culture)?", "id": "Fokus pada perbaikan proses, bukan orang." },
  { "en": "Bagaimana Anda menanamkan orientasi pada pelanggan?", "id": "Jadikan kepuasan pelanggan sebagai KPI utama." },
  { "en": "Pentingnya memahami analisis SWOT?", "id": "Mengetahui kekuatan, kelemahan, peluang, ancaman." },
  { "en": "Bagaimana Anda menangani krisis reputasi?", "id": "Bertindak cepat, jujur, dan bertanggung jawab." },
  { "en": "Cara Anda membangun budaya kerja yang sehat?", "id": "Promosikan respek, keseimbangan, dan komunikasi." },
  { "en": "Bagaimana Anda menghadapi tuntutan publik?", "id": "Tangani secara hukum, berikan pernyataan resmi." },
  { "en": "Pentingnya kepemimpinan transformasional bagi perubahan?", "id": "Menginspirasi tim untuk melihat visi baru." },
  { "en": "Bagaimana Anda mengatasi kebuntuan dalam tim?", "id": "Ajak diskusi dari sudut pandang baru." },
  { "en": "Cara Anda mengelola tim dari generasi Z?", "id": "Beri makna, fleksibilitas, dan teknologi." },
  { "en": "Bagaimana Anda memprioritaskan saat semua penting?", "id": "Lihat dampak terbesar dan urgensi tertinggi." },
  { "en": "Pentingnya kemampuan menulis proposal proyek?", "id": "Meyakinkan stakeholder untuk mendanai ide." },
  { "en": "Bagaimana Anda menangani permintaan klien sulit?", "id": "Dengarkan kebutuhannya, kelola ekspektasinya." },
  { "en": "Cara Anda mencegah tim kelelahan mental?", "id": "Promosikan cuti, jaga beban kerja wajar." },
  { "en": "Bagaimana Anda membangun citra pemimpin yang adil?", "id": "Buat keputusan objektif, tidak memihak." },
  { "en": "Pentingnya memiliki jaringan profesional beragam?", "id": "Mendapat wawasan dari berbagai bidang." },
  { "en": "Bagaimana Anda menghadapi bawahan yang pasif-agresif?", "id": "Ajak bicara langsung, tanyakan masalahnya." },
  { "en": "Cara Anda memastikan kualitas terjemahan?", "id": "Gunakan penerjemah profesional, lakukan review." },
  { "en": "Bagaimana Anda mempromosikan ide ke manajemen atas?", "id": "Sajikan dengan data, fokus pada keuntungan." },
  { "en": "Pentingnya kesadaran akan keamanan informasi?", "id": "Melindungi aset digital dari ancaman." },
  { "en": "Bagaimana Anda menangani kesalahan dalam kontrak?", "id": "Segera perbaiki, komunikasikan ke semua pihak." },
  { "en": "Cara menyeimbangkan antara data dan intuisi?", "id": "Gunakan data sebagai dasar, intuisi sebagai pelengkap." },
  { "en": "Bagaimana Anda mengelola karyawan 'superstar'?", "id": "Berikan tantangan, jangan biarkan dia arogan." },
  { "en": "Pentingnya kemampuan mengelola perubahan?", "id": "Agar organisasi tetap relevan dan bertahan." },
  { "en": "Bagaimana Anda menghadapi ketidakpastian regulasi?", "id": "Pantau perkembangan, siapkan beberapa skenario." },
  { "en": "Cara Anda mendorong tim untuk proaktif?", "id": "Apresiasi inisiatif, jangan hukum kesalahan." },
  { "en": "Bagaimana Anda memastikan keputusan grup berkualitas?", "id": "Dorong semua berpendapat, hindari groupthink." },
  { "en": "Pentingnya memahami hukum ketenagakerjaan?", "id": "Melindungi perusahaan dan hak karyawan." },
  { "en": "Bagaimana Anda mengatasi bias bawah sadar?", "id": "Sadar akan bias, ambil keputusan perlahan." },
  { "en": "Cara Anda mengelola harapan yang tidak realistis?", "id": "Edukasi stakeholder tentang realita di lapangan." },
  { "en": "Bagaimana Anda memotivasi tim yang demotivasi?", "id": "Cari akar masalah, berikan tujuan baru." },
  { "en": "Pentingnya kepemimpinan yang otentik?", "id": "Jujur pada diri sendiri, membangun kepercayaan." },
  { "en": "Bagaimana Anda menangani pembocoran data internal?", "id": "Investigasi, perketat keamanan, ambil tindakan." },
  { "en": "Cara Anda menjaga rapat agar singkat & padat?", "id": "Gunakan timer, patuhi agenda, buat kesimpulan." },
  { "en": "Bagaimana Anda membangun rencana suksesi?", "id": "Identifikasi posisi kunci, siapkan calon internal." },
  { "en": "Pentingnya kemampuan resolusi konflik?", "id": "Menjaga keharmonisan dan produktivitas tim." },
  { "en": "Bagaimana Anda menangani perubahan budaya organisasi?", "id": "Komunikasikan visi, libatkan karyawan, sabar." },
  { "en": "Cara Anda mengelola proyek dengan vendor luar?", "id": "Buat kontrak jelas, komunikasi rutin, monitor." },
  { "en": "Bagaimana Anda menjaga optimisme tim?", "id": "Fokus pada kemajuan, rayakan kemenangan kecil." },
  { "en": "Pentingnya memberikan umpan balik tepat waktu?", "id": "Agar relevan dan bisa segera ditindaklanjuti." },
  { "en": "Bagaimana Anda menghadapi kegagalan di depan umum?", "id": "Akui, tunjukkan penyesalan, jelaskan perbaikan." },
  { "en": "Cara Anda menciptakan proses kerja yang agile?", "id": "Iterasi cepat, adaptif terhadap perubahan." },
  { "en": "Bagaimana Anda memimpin tim ahli?", "id": "Fasilitasi kerja mereka, jangan atur mikronya." },
  { "en": "Pentingnya kemampuan beradaptasi dengan teknologi baru?", "id": "Untuk meningkatkan produktivitas dan efisiensi." },
  { "en": "Bagaimana Anda menanggapi komplain di medsos?", "id": "Tanggapi cepat, ajak ke jalur pribadi." },
  { "en": "Cara Anda membangun budaya sadar biaya?", "id": "Jelaskan pentingnya efisiensi, beri contoh." },
  { "en": "Bagaimana Anda mengukur kesuksesan sebuah proyek?", "id": "Sesuai target, tepat waktu, dalam anggaran." },
  { "en": "Pentingnya kemampuan delegasi untuk pengembangan tim?", "id": "Memberi kesempatan belajar dan tanggung jawab." },
  { "en": "Bagaimana Anda menangani anggota tim yang pesimis?", "id": "Tunjukkan data positif, pecah masalah jadi kecil." },
  { "en": "Cara Anda menyeimbangkan antara persahabatan & profesionalisme?", "id": "Jaga batasan jelas di lingkungan kerja." },
  { "en": "Bagaimana Anda mengelola gosip di kantor?", "id": "Jangan berpartisipasi, luruskan jika merugikan." },
  { "en": "Pentingnya berpikir holistik sebagai manajer?", "id": "Memahami dampak keputusan pada keseluruhan sistem." },
  { "en": "Bagaimana Anda mengatasi bias dalam evaluasi kinerja?", "id": "Gunakan kriteria objektif, kumpulkan banyak data." },
  { "en": "Cara Anda mengelola tim dengan gaya kerja beda?", "id": "Fokus pada hasil akhir, bukan caranya." },
  { "en": "Bagaimana Anda menjaga proyek tetap pada jalurnya?", "id": "Gunakan software manajemen, adakan rapat rutin." },
  { "en": "Pentingnya ketangguhan mental dalam memimpin?", "id": "Tetap stabil di bawah tekanan berat." },
  { "en": "Bagaimana Anda menangani perubahan selera pasar?", "id": "Riset pasar, inovasi produk, adaptasi cepat." },
  { "en": "Cara Anda membangun reputasi sebagai pemecah masalah?", "id": "Selalu tawarkan solusi, bukan hanya masalah." },
  { "en": "Bagaimana Anda mengelola tim yang sedang berduka?", "id": "Tunjukkan empati, berikan fleksibilitas, dukung." },
  { "en": "Pentingnya 'psychological safety' di tim?", "id": "Agar orang berani ambil risiko & bicara." },
  { "en": "Bagaimana Anda menghadapi tekanan kuartalan?", "id": "Fokus pada prioritas, jangan korbankan kualitas." },
  { "en": "Cara Anda memisahkan fakta dari opini?", "id": "Cari bukti dan data pendukung." },
  { "en": "Bagaimana Anda memastikan rencana berjalan lancar?", "id": "Komunikasikan jelas, siapkan rencana cadangan." },
  { "en": "Pentingnya kepemimpinan inklusif di era modern?", "id": "Memanfaatkan keberagaman sebagai kekuatan tim." },
  { "en": "Bagaimana Anda mengelola rapat brainstorming efektif?", "id": "Kuantitas ide dulu, baru kualitas." },
  { "en": "Cara Anda menangani anggota tim yang defensif?", "id": "Gunakan pendekatan 'saya', bukan 'kamu'." },
  { "en": "Bagaimana Anda membangun kolaborasi dengan universitas?", "id": "Tawarkan magang, proyek riset bersama." },
  { "en": "Pentingnya manajemen reputasi online?", "id": "Citra digital Anda adalah aset penting." },
  { "en": "Bagaimana Anda mengatasi kegagalan berulang tim?", "id": "Analisis akar masalahnya, ubah sistemnya." },
  { "en": "Cara Anda menolak permintaan promosi?", "id": "Jelaskan alasannya, berikan jalur pengembangan." },
  { "en": "Bagaimana Anda membangun citra perusahaan inovatif?", "id": "Luncurkan produk baru, dorong budaya eksperimen." },
  { "en": "Bagaimana Anda memimpin rapat dewan?", "id": "Siapkan agenda matang, fasilitasi diskusi strategis." },
  { "en": "Pentingnya memahami laporan arus kas?", "id": "Mengetahui kesehatan likuiditas operasional perusahaan." },
  { "en": "Menghadapi rekan yang mengambil kredit kerjamu?", "id": "Bicara personal, tunjukkan bukti kontribusi." },
  { "en": "Bagaimana Anda menyederhanakan birokrasi?", "id": "Pangkas alur tidak perlu, digitalisasi proses." },
  { "en": "Cara Anda memastikan kerahasiaan proyek strategis?", "id": "Bentuk tim inti, gunakan NDA." },
  { "en": "Bagaimana sikapmu pada kegagalan inovasi?", "id": "Anggap sebagai investasi pembelajaran, coba lagi." },
  { "en": "Pentingnya 'reverse mentoring' di kantor?", "id": "Senior belajar dari junior, terutama teknologi." },
  { "en": "Bagaimana Anda menangani serangan siber?", "id": "Isolasi sistem, aktifkan tim respons krisis." },
  { "en": "Cara Anda mengelola proyek skala besar?", "id": "Gunakan metodologi, pecah jadi fase-fase." },
  { "en": "Bagaimana Anda menjaga api semangat tim?", "id": "Komunikasikan visi, rayakan progres, beri dukungan." },
  { "en": "Sikap terhadap bawahan yang sering berdebat?", "id": "Hargai pemikiran kritisnya, arahkan agar konstruktif." },
  { "en": "Pentingnya manajemen reputasi pribadi online?", "id": "Citra digital Anda memengaruhi karir." },
  { "en": "Bagaimana Anda menghadapi perubahan CEO?", "id": "Pahami visi baru, tunjukkan dukungan adaptif." },
  { "en": "Cara Anda menciptakan budaya 'speak-up'?", "id": "Jamin tidak ada hukuman untuk masukan." },
  { "en": "Bagaimana Anda memastikan layanan inklusif?", "id": "Pahami kebutuhan beragam, desain untuk semua." },
  { "en": "Pentingnya berpikir 'first principles'?", "id": "Memecah masalah ke elemen paling dasar." },
  { "en": "Bagaimana Anda menghadapi atasan yang plin-plan?", "id": "Minta konfirmasi tertulis, dokumentasikan keputusan." },
  { "en": "Cara Anda mengelola aliansi strategis?", "id": "Jaga komunikasi, pastikan tujuan bersama tercapai." },
  { "en": "Bagaimana Anda membangun tim yang resilien?", "id": "Latih hadapi tekanan, bangun ikatan kuat." },
  { "en": "Pentingnya kemampuan negosiasi kontrak besar?", "id": "Mengamankan keuntungan dan memitigasi risiko." },
  { "en": "Bagaimana Anda menolak tekanan untuk berbuat curang?", "id": "Pegang teguh integritas, siap hadapi konsekuensi." },
  { "en": "Cara Anda menjaga hubungan dengan regulator?", "id": "Proaktif, transparan, dan patuh aturan." },
  { "en": "Bagaimana Anda merancang program pengembangan karir?", "id": "Petakan kompetensi, sediakan jalur yang jelas." },
  { "en": "Pentingnya kecerdasan kultural dalam bisnis global?", "id": "Memahami norma, menghindari kesalahan fatal." },
  { "en": "Bagaimana Anda menangani anggota tim yang toxic?", "id": "Beri peringatan tegas, dokumentasikan, eskalasi." },
  { "en": "Cara Anda memastikan kualitas data akurat?", "id": "Implementasikan proses validasi data berlapis." },
  { "en": "Bagaimana Anda menjaga keamanan komunikasi tim?", "id": "Gunakan platform terenkripsi, edukasi tim." },
  { "en": "Pentingnya kemampuan memimpin transformasi digital?", "id": "Mengubah cara kerja menjadi lebih efisien." },
  { "en": "Bagaimana Anda menghadapi penarikan produk massal?", "id": "Komunikasikan transparan, tangani keluhan dengan baik." },
  { "en": "Cara Anda mengatasi budaya kerja 'meeting marathon'?", "id": "Audit rapat, tentukan tujuan setiap pertemuan." },
  { "en": "Bagaimana Anda menanamkan pola pikir bertumbuh?", "id": "Hargai usaha dan pembelajaran, bukan bakat." },
  { "en": "Pentingnya memahami 'customer lifetime value'?", "id": "Fokus menjaga pelanggan jangka panjang." },
  { "en": "Bagaimana Anda mengelola krisis komunikasi?", "id": "Bentuk tim, siapkan pesan kunci, bertindak." },
  { "en": "Cara Anda membangun budaya 'psychological safety'?", "id": "Izinkan kegagalan, hargai kerentanan, dengarkan." },
  { "en": "Bagaimana Anda menghadapi aktivisme karyawan?", "id": "Buka dialog, dengarkan aspirasi, cari titik temu." },
  { "en": "Pentingnya kepemimpinan yang agile?", "id": "Cepat beradaptasi dengan perubahan pasar." },
  { "en": "Bagaimana Anda mengatasi kebuntuan dalam proyek?", "id": "Evaluasi ulang, cari perspektif baru." },
  { "en": "Cara Anda mengelola tim dengan anggota 'remote'?", "id": "Fokus pada hasil, komunikasi asinkron, percaya." },
  { "en": "Bagaimana Anda memprioritaskan kesehatan mental tim?", "id": "Dorong istirahat, sediakan akses konseling." },
  { "en": "Pentingnya kemampuan menulis siaran pers?", "id": "Mengontrol narasi, menyampaikan berita secara efektif." },
  { "en": "Bagaimana Anda menangani klien yang 'ghosting'?", "id": "Follow up sopan, tanyakan kendala, tutup." },
  { "en": "Cara Anda mencegah kelelahan akibat perubahan?", "id": "Komunikasikan kemajuan, beri waktu untuk adaptasi." },
  { "en": "Bagaimana Anda membangun citra pemimpin visioner?", "id": "Komunikasikan masa depan yang menginspirasi." },
  { "en": "Pentingnya memiliki dewan penasihat?", "id": "Mendapat perspektif objektif dari para ahli." },
  { "en": "Bagaimana Anda menghadapi bawahan yang lebih tua?", "id": "Hargai pengalaman mereka, libatkan dalam keputusan." },
  { "en": "Cara Anda memastikan konsistensi brand voice?", "id": "Buat panduan gaya, latih semua tim." },
  { "en": "Bagaimana Anda mempromosikan ide radikal?", "id": "Mulai dari skala kecil, tunjukkan bukti." },
  { "en": "Pentingnya kesadaran akan 'unconscious bias'?", "id": "Menghindari keputusan yang tidak adil." },
  { "en": "Bagaimana Anda menangani merger dan akuisisi?", "id": "Fokus pada integrasi budaya dan sistem." },
  { "en": "Cara menyeimbangkan otonomi tim dengan pengawasan?", "id": "Tetapkan batasan jelas, monitor hasil akhirnya." },
  { "en": "Bagaimana Anda mengelola tim yang berkinerja tinggi?", "id": "Berikan tantangan baru, jangan halangi mereka." },
  { "en": "Pentingnya kemampuan mengelola suksesi kepemimpinan?", "id": "Memastikan kelangsungan dan stabilitas organisasi." },
  { "en": "Bagaimana Anda menghadapi dilema etis yang kompleks?", "id": "Gunakan kerangka etika, diskusikan dengan mentor." },
  { "en": "Cara Anda mendorong tim untuk berpikir kritis?", "id": "Ajukan pertanyaan 'mengapa', tantang asumsi." },
  { "en": "Bagaimana Anda memastikan keputusan didukung semua?", "id": "Libatkan perwakilan, komunikasikan alasan keputusan." },
  { "en": "Pentingnya memahami geopolitik bagi bisnis?", "id": "Mengantisipasi risiko dan peluang pasar global." },
  { "en": "Bagaimana Anda mengatasi bias dalam data?", "id": "Pahami sumbernya, gunakan model yang adil." },
  { "en": "Cara Anda mengelola ekspektasi dewan direksi?", "id": "Komunikasi transparan, sajikan data akurat." },
  { "en": "Bagaimana Anda memotivasi tim di tengah ketidakpastian?", "id": "Fokus pada hal yang bisa dikontrol." },
  { "en": "Pentingnya kepemimpinan yang melayani (servant leadership)?", "id": "Prioritaskan pertumbuhan dan kesejahteraan tim." },
  { "en": "Bagaimana Anda menangani pelanggaran data besar?", "id": "Transparan ke publik, perbaiki celah keamanan." },
  { "en": "Cara Anda menjaga rapat tetap strategis?", "id": "Hindari pembahasan teknis, fokus gambaran besar." },
  { "en": "Bagaimana Anda membangun rencana pengembangan individu?", "id": "Diskusikan aspirasi, identifikasi gap kompetensi." },
  { "en": "Pentingnya kemampuan resolusi konflik tingkat tinggi?", "id": "Menangani sengketa kompleks antar stakeholder." },
  { "en": "Bagaimana Anda mengkomunikasikan perubahan yang sulit?", "id": "Jujur, empatik, dan jelaskan alasannya." },
  { "en": "Cara Anda mengelola proyek dengan ketidakpastian tinggi?", "id": "Gunakan pendekatan iteratif, adaptasi cepat." },
  { "en": "Bagaimana Anda menjaga optimisme pribadi?", "id": "Fokus pada hal positif, syukuri pencapaian." },
  { "en": "Pentingnya memberikan umpan balik ke atas?", "id": "Membantu atasan berkembang dan memperbaiki tim." },
  { "en": "Bagaimana Anda menghadapi kegagalan di depan investor?", "id": "Jujur, tunjukkan pelajaran, presentasikan rencana baru." },
  { "en": "Cara Anda menciptakan proses rekrutmen inklusif?", "id": "Gunakan bahasa netral, panel wawancara beragam." },
  { "en": "Bagaimana Anda memimpin tim peneliti/ilmuwan?", "id": "Berikan kebebasan intelektual, lindungi dari birokrasi." },
  { "en": "Pentingnya kemampuan beradaptasi dengan model kerja hybrid?", "id": "Menjaga produktivitas dan keadilan bagi semua." },
  { "en": "Bagaimana Anda menanggapi boikot produk?", "id": "Pahami alasannya, buka dialog dengan publik." },
  { "en": "Cara Anda membangun budaya continuous improvement?", "id": "Dorong eksperimen, rayakan pembelajaran dari kegagalan." },
  { "en": "Bagaimana Anda mengukur dampak sosial perusahaan?", "id": "Gunakan metrik ESG, laporkan secara transparan." },
  { "en": "Pentingnya kemampuan delegasi strategis?", "id": "Mendelegasikan tugas sesuai kekuatan dan potensi." },
  { "en": "Bagaimana Anda menangani anggota tim yang sinis?", "id": "Dengarkan kekhawatirannya, tunjukkan data positif." },
  { "en": "Cara Anda menyeimbangkan transparansi dan kerahasiaan?", "id": "Transparan soal proses, rahasia soal substansi." },
  { "en": "Bagaimana Anda mengelola gosip tentang diri Anda?", "id": "Abaikan jika tidak benar, klarifikasi jika perlu." },
  { "en": "Pentingnya berpikir 'systems thinking'?", "id": "Memahami bagaimana satu perubahan mempengaruhi lainnya." },
  { "en": "Bagaimana Anda mengatasi bias otorisasi?", "id": "Dorong tim untuk menantang keputusan Anda." },
  { "en": "Cara Anda mengelola tim dengan disabilitas?", "id": "Sediakan akomodasi, fokus pada kemampuan mereka." },
  { "en": "Bagaimana Anda menjaga proyek tetap inovatif?", "id": "Alokasikan waktu untuk eksplorasi, hargai ide." },
  { "en": "Pentingnya ketangguhan dalam negosiasi sulit?", "id": "Tetap pada tujuan meski ada tekanan." },
  { "en": "Bagaimana Anda menangani krisis rantai pasok?", "id": "Cari pemasok alternatif, komunikasikan ke pelanggan." },
  { "en": "Cara Anda membangun reputasi sebagai inovator?", "id": "Terus mencoba hal baru, jangan takut gagal." },
  { "en": "Bagaimana Anda mengelola tim yang berduka bersama?", "id": "Sediakan ruang, tunjukkan dukungan, beri fleksibilitas." },
  { "en": "Pentingnya 'intellectual humility' bagi pemimpin?", "id": "Mengakui bahwa Anda tidak tahu segalanya." },
  { "en": "Bagaimana Anda menghadapi tekanan aktivis investor?", "id": "Dengarkan tuntutan, komunikasikan strategi jangka panjang." },
  { "en": "Cara Anda memisahkan sinyal dari kebisingan?", "id": "Fokus pada data kunci, abaikan informasi irelevan." },
  { "en": "Bagaimana Anda memastikan rencana strategis dieksekusi?", "id": "Jabarkan jadi KPI, monitor secara berkala." },
  { "en": "Pentingnya kepemimpinan transformatif di era disrupsi?", "id": "Membawa organisasi melewati perubahan besar." },
  { "en": "Bagaimana Anda mengelola rapat 'town hall'?", "id": "Transparan, siapkan sesi tanya jawab terbuka." },
  { "en": "Cara Anda menangani anggota tim yang cemburu?", "id": "Fokus pada keadilan, apresiasi berbasis kinerja." },
  { "en": "Bagaimana Anda membangun kemitraan dengan pemerintah?", "id": "Cari program sinergis, bangun kepercayaan." },
  { "en": "Pentingnya manajemen krisis di media sosial?", "id": "Respons cepat, empati, dan transparan." },
  { "en": "Bagaimana Anda mengatasi kegagalan budaya perusahaan?", "id": "Akui masalah, mulai dari kepemimpinan, evaluasi." },
  { "en": "Cara Anda menolak permintaan kenaikan gaji?", "id": "Jelaskan struktur gaji, tawarkan non-finansial." },
  { "en": "Bagaimana Anda membangun citra perusahaan berkelanjutan?", "id": "Integrasikan praktik hijau, laporkan dampaknya." },
  { "en": "Bagaimana Anda memimpin saat tidak populer?", "id": "Fokus pada visi, komunikasikan alasan keputusan." },
  { "en": "Pentingnya laporan keberlanjutan (sustainability report)?", "id": "Menunjukkan komitmen pada lingkungan dan sosial." },
  { "en": "Menghadapi rekan yang selalu negatif?", "id": "Batasi interaksi, jangan biarkan memengaruhi Anda." },
  { "en": "Bagaimana Anda memvalidasi keluhan pelanggan?", "id": "Selidiki masalahnya, jangan langsung menyalahkan." },
  { "en": "Cara Anda menjaga kerahasiaan gaji karyawan?", "id": "Batasi akses data, gunakan sistem aman." },
  { "en": "Bagaimana sikapmu pada proyek yang gagal?", "id": "Ambil pelajaran, akui, dan bergerak maju." },
  { "en": "Pentingnya 'learning agility' bagi pemimpin?", "id": "Cepat belajar dari pengalaman dan beradaptasi." },
  { "en": "Bagaimana Anda menangani pelanggaran etika?", "id": "Laporkan sesuai prosedur, jangan diam saja." },
  { "en": "Cara Anda mengelola proyek warisan (legacy)?", "id": "Pahami sejarahnya, modernisasi jika memungkinkan." },
  { "en": "Bagaimana Anda menyalakan kembali motivasi tim?", "id": "Tetapkan tujuan kecil, rayakan setiap kemenangan." },
  { "en": "Sikap terhadap bawahan yang melangkahi Anda?", "id": "Ajak bicara, jelaskan alur komunikasi." },
  { "en": "Pentingnya manajemen krisis komunikasi?", "id": "Melindungi reputasi saat terjadi masalah." },
  { "en": "Bagaimana Anda menghadapi perubahan teknologi disruptif?", "id": "Pelajari dampaknya, siapkan strategi adaptasi." },
  { "en": "Cara Anda membangun budaya kerja remote-first?", "id": "Fokus pada hasil, sediakan tool kolaborasi." },
  { "en": "Bagaimana Anda memastikan layanan non-diskriminatif?", "id": "Latih staf, buat SOP yang jelas." },
  { "en": "Pentingnya berpikir probabilistik dalam bisnis?", "id": "Memperkirakan kemungkinan hasil, kelola risiko." },
  { "en": "Bagaimana Anda menghadapi atasan narsistik?", "id": "Jaga batasan, fokus pada fakta, dokumentasikan." },
  { "en": "Cara Anda mengelola ekspektasi stakeholder eksternal?", "id": "Komunikasi reguler, transparan soal progres." },
  { "en": "Bagaimana Anda membangun tim yang beragam?", "id": "Rekrut dari berbagai latar belakang, inklusif." },
  { "en": "Pentingnya kemampuan negosiasi dengan serikat pekerja?", "id": "Mencapai kesepakatan yang adil bagi semua." },
  { "en": "Bagaimana Anda menolak permintaan teman di kerja?", "id": "Jelaskan kebijakan, tetap jaga pertemanan." },
  { "en": "Cara Anda menjaga citra baik di komunitas lokal?", "id": "Berpartisipasi dalam kegiatan sosial, dengarkan aspirasi." },
  { "en": "Bagaimana Anda merancang 'individual development plan'?", "id": "Diskusikan tujuan karir, identifikasi kebutuhan." },
  { "en": "Pentingnya kecerdasan emosional dalam penjualan?", "id": "Memahami kebutuhan pelanggan, membangun hubungan." },
  { "en": "Bagaimana Anda menangani anggota tim yang 'burnout'?", "id": "Dorong istirahat, evaluasi beban kerja." },
  { "en": "Cara Anda memastikan kualitas terjamin (QA)?", "id": "Buat checklist, lakukan pengujian, libatkan pengguna." },
  { "en": "Bagaimana Anda mengelola akses data sensitif?", "id": "Gunakan kontrol akses berbasis peran (RBAC)." },
  { "en": "Pentingnya kemampuan memimpin rapat hybrid?", "id": "Pastikan partisipasi setara antara remote & onsite." },
  { "en": "Bagaimana Anda menghadapi kegagalan peluncuran besar?", "id": "Tarik kembali, komunikasikan, analisis, perbaiki." },
  { "en": "Cara Anda mengatasi budaya 'selalu sibuk'?", "id": "Promosikan kerja cerdas, bukan kerja keras." },
  { "en": "Bagaimana Anda menanamkan pola pikir 'customer-centric'?", "id": "Libatkan pelanggan dalam proses desain." },
  { "en": "Pentingnya memahami metrik keuangan kunci?", "id": "Untuk mengukur kesehatan dan kinerja bisnis." },
  { "en": "Bagaimana Anda mengelola krisis produk berbahaya?", "id": "Recall segera, investigasi, komunikasikan transparan." },
  { "en": "Cara Anda membangun budaya kerja yang fun?", "id": "Adakan kegiatan tim, rayakan hal-hal kecil." },
  { "en": "Bagaimana Anda menghadapi protes dari warga?", "id": "Dengarkan tuntutan, buka ruang dialog." },
  { "en": "Pentingnya kepemimpinan yang berempati?", "id": "Memahami dan peduli pada perasaan tim." },
  { "en": "Bagaimana Anda mengatasi kebuntuan dalam negosiasi?", "id": "Fokus pada kepentingan, bukan posisi." },
  { "en": "Cara Anda mengelola tim 'gig economy'?", "id": "Berikan brief jelas, hargai fleksibilitas mereka." },
  { "en": "Bagaimana Anda memprioritaskan tugas pengembangan diri?", "id": "Sesuaikan dengan tujuan karir jangka panjang." },
  { "en": "Pentingnya kemampuan menulis narasi data?", "id": "Menceritakan insight di balik angka-angka." },
  { "en": "Bagaimana Anda menangani klien yang minta diskon terus?", "id": "Jelaskan nilai produk, tawarkan paket." },
  { "en": "Cara Anda mencegah kelelahan akibat rapat virtual?", "id": "Jadwalkan jeda, jangan rapat back-to-back." },
  { "en": "Bagaimana Anda membangun citra pemimpin yang tegas?", "id": "Konsisten, adil, dan berani ambil keputusan." },
  { "en": "Pentingnya memiliki 'sounding board' pribadi?", "id": "Tempat menguji ide sebelum dipresentasikan." },
  { "en": "Bagaimana Anda menghadapi bawahan yang lebih berpengalaman?", "id": "Manfaatkan pengalamannya, posisikan sebagai mitra." },
  { "en": "Cara Anda memastikan konsistensi pesan pemasaran?", "id": "Gunakan panduan merek, koordinasi antar kanal." },
  { "en": "Bagaimana Anda mempromosikan ide disruptif?", "id": "Bangun prototipe, tunjukkan potensi dampaknya." },
  { "en": "Pentingnya kesadaran akan dampak lingkungan?", "id": "Menjalankan bisnis yang bertanggung jawab." },
  { "en": "Bagaimana Anda menangani restrukturisasi organisasi?", "id": "Komunikasikan alasannya, kelola dampak pada karyawan." },
  { "en": "Cara menyeimbangkan inovasi radikal dan inkremental?", "id": "Alokasikan portofolio untuk keduanya secara seimbang." },
  { "en": "Bagaimana Anda mengelola karyawan berkinerja rendah?", "id": "Buat 'performance improvement plan' (PIP)." },
  { "en": "Pentingnya kemampuan mengelola suksesi internal?", "id": "Menjamin kelangsungan kepemimpinan dari dalam." },
  { "en": "Bagaimana Anda menghadapi dilema antara profit & etika?", "id": "Pilih etika, profit jangka panjang mengikuti." },
  { "en": "Cara Anda mendorong tim untuk berani gagal?", "id": "Hargai proses belajar dari setiap kegagalan." },
  { "en": "Bagaimana Anda memastikan keputusan strategis dipahami?", "id": "Komunikasikan berulang kali melalui berbagai media." },
  { "en": "Pentingnya memahami tren makroekonomi?", "id": "Mengantisipasi perubahan pasar dan kebijakan." },
  { "en": "Bagaimana Anda mengatasi bias dalam AI?", "id": "Audit algoritma, gunakan data yang representatif." },
  { "en": "Cara Anda mengelola ekspektasi investor?", "id": "Berikan proyeksi realistis, laporkan progres transparan." },
  { "en": "Bagaimana Anda memotivasi tim yang kehilangan proyek?", "id": "Akui kekecewaan, fokus pada peluang baru." },
  { "en": "Pentingnya kepemimpinan yang memberdayakan?", "id": "Memberi tim otonomi untuk mencapai tujuan." },
  { "en": "Bagaimana Anda menangani serangan 'phishing'?", "id": "Edukasi karyawan, implementasi filter email kuat." },
  { "en": "Cara Anda membuat rapat 'all-hands' efektif?", "id": "Sajikan visi besar, rayakan kesuksesan, jujur." },
  { "en": "Bagaimana Anda membangun rencana karir untuk tim?", "id": "Pahami aspirasi, cocokkan dengan kebutuhan organisasi." },
  { "en": "Pentingnya kemampuan mediasi konflik?", "id": "Menjadi penengah yang adil dan tidak memihak." },
  { "en": "Bagaimana Anda mengkomunikasikan pemutusan hubungan kerja?", "id": "Lakukan dengan hormat, empatik, dan privat." },
  { "en": "Cara Anda mengelola proyek dengan anggaran membengkak?", "id": "Identifikasi penyebab, negosiasi ulang, cari efisiensi." },
  { "en": "Bagaimana Anda menjaga optimisme di masa krisis?", "id": "Komunikasikan harapan, fokus pada langkah kecil." },
  { "en": "Pentingnya memberikan umpan balik spesifik?", "id": "Agar orang tahu persis apa yang diperbaiki." },
  { "en": "Bagaimana Anda menghadapi kegagalan di depan tim?", "id": "Ambil tanggung jawab, jangan menyalahkan orang lain." },
  { "en": "Cara Anda menciptakan proses kerja yang efisien?", "id": "Petakan alur, hilangkan hambatan (bottleneck)." },
  { "en": "Bagaimana Anda memimpin tim inovator?", "id": "Beri kebebasan, lindungi dari tekanan, sediakan sumber daya." },
  { "en": "Pentingnya kemampuan beradaptasi dengan budaya baru?", "id": "Menghormati kebiasaan lokal, membangun hubungan." },
  { "en": "Bagaimana Anda menanggapi ulasan negatif online?", "id": "Tanggapi profesional, tawarkan solusi, jangan berdebat." },
  { "en": "Cara Anda membangun budaya 'zero accident'?", "id": "Prioritaskan keselamatan, berikan pelatihan, tegakkan aturan." },
  { "en": "Bagaimana Anda mengukur efektivitas program mentoring?", "id": "Lihat progres karir mentee dan kepuasan." },
  { "en": "Pentingnya kemampuan delegasi untuk fokus?", "id": "Agar bisa fokus pada tugas strategis." },
  { "en": "Bagaimana Anda menangani anggota tim yang pasif?", "id": "Libatkan secara personal, berikan tugas spesifik." },
  { "en": "Cara Anda menyeimbangkan antara hasil dan proses?", "id": "Hasil penting, tapi proses baik berkelanjutan." },
  { "en": "Bagaimana Anda mengelola konflik antar teman?", "id": "Tetap objektif, pisahkan urusan personal & kerja." },
  { "en": "Pentingnya berpikir jangka panjang dalam karir?", "id": "Membangun fondasi untuk kesuksesan masa depan." },
  { "en": "Bagaimana Anda mengatasi bias dalam wawancara?", "id": "Gunakan pertanyaan terstruktur, nilai berbasis bukti." },
  { "en": "Cara Anda mengelola tim 'baby boomers'?", "id": "Hargai pengalaman, berikan stabilitas, hormati hierarki." },
  { "en": "Bagaimana Anda menjaga pengetahuan tetap terorganisir?", "id": "Gunakan basis pengetahuan (knowledge base) terpusat." },
  { "en": "Pentingnya kecerdasan politik (political intelligence)?", "id": "Memahami peta kekuatan untuk mencapai tujuan." },
  { "en": "Bagaimana Anda menangani proyek yang kehilangan sponsor?", "id": "Cari sponsor baru, atau evaluasi ulang proyek." },
  { "en": "Cara Anda menciptakan rasa urgensi positif?", "id": "Jelaskan peluang yang ada, bukan ancaman." },
  { "en": "Bagaimana Anda memastikan semua perspektif didengar?", "id": "Minta pendapat dari yang paling pendiam." },
  { "en": "Pentingnya ketangguhan (resilience) finansial?", "id": "Memiliki cadangan untuk menghadapi masa sulit." },
  { "en": "Bagaimana Anda menangani perubahan permintaan pasar?", "id": "Lakukan riset, adaptasikan produk atau layanan." },
  { "en": "Cara Anda membangun reputasi sebagai orang diandalkan?", "id": "Selalu tepati janji dan komitmen Anda." },
  { "en": "Bagaimana Anda mengelola tim yang kehilangan anggota kunci?", "id": "Redistribusi tugas, segera cari pengganti." },
  { "en": "Pentingnya 'psychological capital' di kerja?", "id": "Harapan, efikasi diri, optimisme, dan resiliensi." },
  { "en": "Bagaimana Anda menghadapi tekanan untuk memotong anggaran?", "id": "Identifikasi area non-esensial, prioritaskan pengeluaran." },
  { "en": "Cara Anda memisahkan kritik personal dari profesional?", "id": "Fokus pada perilaku kerja, bukan kepribadian." },
  { "en": "Bagaimana Anda memastikan rencana cadangan (contingency) efektif?", "id": "Uji coba secara berkala, perbarui terus." },
  { "en": "Pentingnya kepemimpinan partisipatif dalam inovasi?", "id": "Melibatkan banyak kepala untuk ide beragam." },
  { "en": "Bagaimana Anda mengelola rapat 'post-mortem' proyek?", "id": "Fokus pada pelajaran, jangan saling menyalahkan." },
  { "en": "Cara Anda menangani anggota tim yang merasa benar sendiri?", "id": "Minta data pendukung, ajak lihat perspektif lain." },
  { "en": "Bagaimana Anda membangun kemitraan strategis jangka panjang?", "id": "Dasari dengan kepercayaan dan keuntungan bersama." },
  { "en": "Pentingnya manajemen energi pribadi di kerja?", "id": "Bekerja sesuai ritme, istirahat teratur." },
  { "en": "Bagaimana Anda mengatasi kegagalan yang memalukan?", "id": "Akui, belajar, dan tunjukkan perbaikan." },
  { "en": "Cara Anda menolak permintaan tanpa merusak hubungan?", "id": "Jelaskan alasanmu dengan jujur dan sopan." },
  { "en": "Bagaimana Anda membangun citra perusahaan yang transparan?", "id": "Buka data, akui kesalahan, komunikasikan terbuka." },
  { "en": "Bagaimana Anda memimpin saat perusahaan merugi?", "id": "Fokus efisiensi, cari peluang, jaga moral." },
  { "en": "Pentingnya laporan Environmental, Social, Governance (ESG)?", "id": "Menarik investor, menunjukkan tanggung jawab perusahaan." },
  { "en": "Menghadapi rekan yang pasif-agresif?", "id": "Ajak bicara langsung, tanyakan maksudnya." },
  { "en": "Bagaimana Anda mengubah keluhan menjadi loyalitas?", "id": "Selesaikan masalahnya, berikan kompensasi lebih." },
  { "en": "Cara Anda menjaga kerahasiaan merger/akuisisi?", "id": "Bentuk tim kecil, gunakan nama sandi." },
  { "en": "Bagaimana sikapmu pada kegagalan proyek mahal?", "id": "Lakukan post-mortem, ambil pelajaran berharga." },
  { "en": "Pentingnya 'ambidextrous leadership' saat ini?", "id": "Menjalankan bisnis inti sambil terus berinovasi." },
  { "en": "Bagaimana Anda menangani 'whistleblower'?", "id": "Lindungi identitasnya, selidiki laporannya serius." },
  { "en": "Cara Anda mengelola proyek dengan timeline mustahil?", "id": "Negosiasi ulang, prioritaskan fitur paling penting." },
  { "en": "Bagaimana Anda membangkitkan semangat setelah PHK?", "id": "Fokus pada masa depan, komunikasikan visi." },
  { "en": "Sikap terhadap bawahan yang ingin pindah tim?", "id": "Dukung aspirasinya, fasilitasi proses transisi." },
  { "en": "Pentingnya manajemen isu dan krisis?", "id": "Mencegah isu kecil menjadi krisis besar." },
  { "en": "Bagaimana Anda menghadapi kemunculan pesaing baru?", "id": "Analisis kekuatannya, perkuat keunggulan kompetitif." },
  { "en": "Cara Anda membangun budaya kerja asinkron?", "id": "Dokumentasi baik, komunikasi tertulis jelas." },
  { "en": "Bagaimana Anda memastikan aksesibilitas layanan digital?", "id": "Uji dengan pengguna disabilitas, ikuti standar." },
  { "en": "Pentingnya berpikir dalam 'skala abu-abu'?", "id": "Tidak semua hitam-putih, pertimbangkan nuansa." },
  { "en": "Bagaimana Anda menghadapi atasan yang temperamental?", "id": "Tetap tenang, jangan terpancing, bicara saat reda." },
  { "en": "Cara Anda mengelola ekspektasi pemerintah?", "id": "Pahami regulasi, jaga komunikasi yang baik." },
  { "en": "Bagaimana Anda membangun tim yang inklusif gender?", "id": "Hilangkan bias rekrutmen, beri kesempatan sama." },
  { "en": "Pentingnya negosiasi dalam kemitraan strategis?", "id": "Memastikan kedua belah pihak mendapatkan keuntungan." },
  { "en": "Bagaimana Anda menolak permintaan dari keluarga?", "id": "Jelaskan konflik kepentingan, tolak dengan sopan." },
  { "en": "Cara Anda menjaga hubungan dengan tokoh masyarakat?", "id": "Libatkan dalam program, dengarkan masukan mereka." },
  { "en": "Bagaimana Anda merancang program suksesi pemimpin?", "id": "Identifikasi talenta kunci, berikan paparan strategis." },
  { "en": "Pentingnya kecerdasan buatan dalam rekrutmen?", "id": "Membantu screening CV, mengurangi bias awal." },
  { "en": "Bagaimana Anda menangani anggota tim yang 'star syndrome'?", "id": "Ingatkan tujuan tim, beri feedback privat." },
  { "en": "Cara Anda memastikan kualitas produk konsisten?", "id": "Gunakan 'statistical process control' (SPC)." },
  { "en": "Bagaimana Anda mengelola data sesuai GDPR/UU PDP?", "id": "Minta persetujuan, jelaskan penggunaan, lindungi data." },
  { "en": "Pentingnya kemampuan memimpin transformasi budaya?", "id": "Mengubah kebiasaan dan nilai-nilai lama." },
  { "en": "Bagaimana Anda menghadapi boikot dari aktivis?", "id": "Buka dialog, pahami tuntutan, tunjukkan data." },
  { "en": "Cara Anda mengatasi budaya 'silo' antar departemen?", "id": "Buat proyek lintas fungsi, rotasi pekerjaan." },
  { "en": "Bagaimana Anda menanamkan 'design thinking'?", "id": "Fokus pada empati, prototyping, dan iterasi." },
  { "en": "Pentingnya memahami 'unit economics'?", "id": "Mengetahui profitabilitas per unit produk/pelanggan." },
  { "en": "Bagaimana Anda mengelola krisis keamanan siber?", "id": "Aktifkan tim respons, isolasi, komunikasikan." },
  { "en": "Cara Anda membangun budaya kerja yang adaptif?", "id": "Hargai fleksibilitas, dorong pembelajaran berkelanjutan." },
  { "en": "Bagaimana Anda menghadapi tuntutan hukum?", "id": "Serahkan pada tim legal, jangan berspekulasi." },
  { "en": "Pentingnya kepemimpinan yang autentik dan rentan?", "id": "Membangun hubungan manusiawi yang lebih dalam." },
  { "en": "Bagaimana Anda mengatasi kebuntuan dalam keputusan?", "id": "Gunakan data, jika buntu, pemimpin memutuskan." },
  { "en": "Cara Anda mengelola tim 'nomaden digital'?", "id": "Fokus pada output, bangun budaya percaya." },
  { "en": "Bagaimana Anda memprioritaskan kesejahteraan karyawan?", "id": "Jadikan sebagai KPI, sediakan program dukungan." },
  { "en": "Pentingnya kemampuan menjelaskan hal teknis ke non-teknis?", "id": "Agar semua stakeholder memahami keputusan." },
  { "en": "Bagaimana Anda menangani klien yang berhenti membayar?", "id": "Kirim pengingat, tawarkan negosiasi, ambil jalur hukum." },
  { "en": "Cara Anda mencegah 'Zoom fatigue'?", "id": "Rapat seperlunya, aktifkan kamera, durasi pendek." },
  { "en": "Bagaimana Anda membangun citra pemimpin yang inspiratif?", "id": "Punya visi besar, komunikasikan dengan semangat." },
  { "en": "Pentingnya memiliki 'personal board of directors'?", "id": "Kelompok mentor untuk berbagai aspek hidup." },
  { "en": "Bagaimana Anda menghadapi bawahan yang meremehkanmu?", "id": "Buktikan dengan kinerja, bangun otoritas." },
  { "en": "Cara Anda memastikan konsistensi pengalaman pelanggan?", "id": "Petakan 'customer journey', standarisasi titik sentuh." },
  { "en": "Bagaimana Anda memvalidasi model bisnis baru?", "id": "Buat 'minimum viable product' (MVP), uji pasar." },
  { "en": "Pentingnya kesadaran akan 'greenwashing'?", "id": "Menghindari klaim lingkungan yang tidak benar." },
  { "en": "Bagaimana Anda menangani proses downsizing?", "id": "Lakukan dengan adil, transparan, dan manusiawi." },
  { "en": "Cara menyeimbangkan efisiensi operasional dan inovasi?", "id": "Gunakan aturan 80/20, alokasikan sumber daya." },
  { "en": "Bagaimana Anda mengelola karyawan dengan masalah pribadi?", "id": "Tunjukkan empati, tawarkan bantuan, jaga batasan." },
  { "en": "Pentingnya membangun 'talent pipeline'?", "id": "Memiliki cadangan talenta untuk posisi kunci." },
  { "en": "Bagaimana Anda menghadapi dilema etis di negara lain?", "id": "Patuhi nilai universal, hormati budaya lokal." },
  { "en": "Cara Anda mendorong tim untuk memberikan kritik?", "id": "Minta secara proaktif, jangan bersikap defensif." },
  { "en": "Bagaimana Anda memastikan keputusan sulit diterima?", "id": "Jelaskan prosesnya, tunjukkan data, komunikasikan dampaknya." },
  { "en": "Pentingnya memahami kebijakan moneter dan fiskal?", "id": "Mengantisipasi dampaknya terhadap bisnis dan pasar." },
  { "en": "Bagaimana Anda mengatasi bias dalam sistem rekomendasi?", "id": "Diversifikasi data latih, audit algoritma." },
  { "en": "Cara Anda mengelola hubungan dengan investor?", "id": "Komunikasi teratur, jujur soal tantangan." },
  { "en": "Bagaimana Anda memotivasi tim setelah kalah tender?", "id": "Evaluasi kekalahan, fokus pada peluang berikutnya." },
  { "en": "Pentingnya kepemimpinan yang melayani di sektor publik?", "id": "Prioritaskan kebutuhan masyarakat di atas segalanya." },
  { "en": "Bagaimana Anda menangani insiden 'insider trading'?", "id": "Investigasi internal, laporkan ke otoritas." },
  { "en": "Cara Anda membuat rapat dewan lebih efektif?", "id": "Kirim materi sebelumnya, fokus pada diskusi." },
  { "en": "Bagaimana Anda membangun program 'high-potential employee'?", "id": "Identifikasi, akselerasi pengembangan, berikan eksposur." },
  { "en": "Pentingnya kemampuan mediasi dalam sengketa bisnis?", "id": "Mencari solusi cepat di luar pengadilan." },
  { "en": "Bagaimana Anda mengkomunikasikan penutupan pabrik?", "id": "Lakukan secara langsung, tawarkan pesangon adil." },
  { "en": "Cara Anda mengelola proyek dengan 'scope creep'?", "id": "Dokumentasikan perubahan, negosiasikan tambahan sumber daya." },
  { "en": "Bagaimana Anda menjaga optimisme saat pasar lesu?", "id": "Fokus pada efisiensi, perkuat hubungan pelanggan." },
  { "en": "Pentingnya memberikan umpan balik 'real-time'?", "id": "Mengoreksi perilaku dengan cepat dan efektif." },
  { "en": "Bagaimana Anda menghadapi kegagalan di depan dewan?", "id": "Sajikan data, jelaskan pelajaran, usulkan perbaikan." },
  { "en": "Cara Anda menciptakan proses rekrutmen 'blind'?", "id": "Hilangkan nama dan identitas dari CV." },
  { "en": "Bagaimana Anda memimpin tim engineer software?", "id": "Beri tujuan jelas, biarkan mereka atur cara." },
  { "en": "Pentingnya kemampuan beradaptasi dengan regulasi baru?", "id": "Memastikan bisnis tetap patuh dan legal." },
  { "en": "Bagaimana Anda menanggapi 'cancel culture'?", "id": "Dengarkan kritik, akui kesalahan, tunjukkan perubahan." },
  { "en": "Cara Anda membangun budaya sadar keamanan siber?", "id": "Pelatihan rutin, simulasi serangan, apresiasi pelaporan." },
  { "en": "Bagaimana Anda mengukur 'employee engagement'?", "id": "Survei rutin (e.g., eNPS), analisis turnover." },
  { "en": "Pentingnya kemampuan delegasi untuk pemberdayaan?", "id": "Memberi kepercayaan dan rasa memiliki." },
  { "en": "Bagaimana Anda menangani anggota tim yang resisten perubahan?", "id": "Pahami kekhawatirannya, jelaskan 'kenapa'-nya, libatkan." },
  { "en": "Cara Anda menyeimbangkan antara data kuantitatif & kualitatif?", "id": "Data 'apa', kualitatif jelaskan 'kenapa'." },
  { "en": "Bagaimana Anda mengelola konflik antara dua direktur?", "id": "Mediasi, cari kepentingan bersama, fasilitasi kompromi." },
  { "en": "Pentingnya berpikir jangka panjang untuk investasi?", "id": "Menghindari keputusan panik, fokus pada pertumbuhan." },
  { "en": "Bagaimana Anda mengatasi bias gender di tempat kerja?", "id": "Edukasi, terapkan kebijakan, beri sanksi." },
  { "en": "Cara Anda mengelola tim dengan zona waktu berbeda?", "id": "Tetapkan jam kerja inti, manfaatkan tools." },
  { "en": "Bagaimana Anda menjaga pengetahuan karyawan yang resign?", "id": "Lakukan serah terima, dokumentasikan dalam sistem." },
  { "en": "Pentingnya 'network effect' dalam bisnis digital?", "id": "Nilai produk meningkat seiring jumlah pengguna." },
  { "en": "Bagaimana Anda menangani proyek yang tidak ada dananya?", "id": "Cari pendanaan, atau tunda hingga ada." },
  { "en": "Cara Anda menciptakan urgensi tanpa menciptakan stres?", "id": "Fokus pada peluang, bukan pada ancaman." },
  { "en": "Bagaimana Anda memastikan suara introvert didengar?", "id": "Minta masukan tertulis sebelum rapat." },
  { "en": "Pentingnya ketangguhan (resilience) organisasi?", "id": "Kemampuan pulih cepat dari guncangan." },
  { "en": "Bagaimana Anda menangani perubahan perilaku konsumen?", "id": "Riset pasar, adaptasi produk dan pemasaran." },
  { "en": "Cara Anda membangun reputasi sebagai pemimpin etis?", "id": "Selalu konsisten antara perkataan dan perbuatan." },
  { "en": "Bagaimana Anda mengelola tim setelah krisis?", "id": "Evaluasi respons, apresiasi tim, fokus pemulihan." },
  { "en": "Pentingnya 'psychological safety' untuk inovasi?", "id": "Orang berani ambil risiko tanpa takut dihukum." },
  { "en": "Bagaimana Anda menghadapi tekanan untuk mencapai target mustahil?", "id": "Negosiasikan ulang, tunjukkan data, ajukan alternatif." },
  { "en": "Cara Anda memisahkan 'urgent' dari 'important'?", "id": "Gunakan Matriks Eisenhower, fokus pada kuadran dua." },
  { "en": "Bagaimana Anda memastikan rencana strategis tetap relevan?", "id": "Review secara berkala, sesuaikan dengan kondisi." },
  { "en": "Pentingnya kepemimpinan yang berpusat pada manusia?", "id": "Manusia adalah aset terpenting perusahaan." },
  { "en": "Bagaimana Anda mengelola rapat 'post-mortem' tanpa menyalahkan?", "id": "Fokus pada 'apa' yang salah, bukan 'siapa'." },
  { "en": "Cara Anda menangani anggota tim yang 'sok tahu'?", "id": "Uji dengan pertanyaan mendalam, minta data." },
  { "en": "Bagaimana Anda membangun kemitraan dengan NGO?", "id": "Cari kesamaan visi, rancang program bersama." },
  { "en": "Pentingnya manajemen reputasi di era digital?", "id": "Satu kesalahan bisa viral dalam sekejap." },
  { "en": "Bagaimana Anda memimpin saat turnaround perusahaan?", "id": "Komunikasikan visi baru, ambil keputusan cepat." },
  { "en": "Pentingnya 'circular economy' bagi bisnis?", "id": "Mengurangi limbah, menciptakan nilai baru." },
  { "en": "Menghadapi rekan kerja yang pesimis?", "id": "Fokus pada fakta positif, jangan terbawa." },
  { "en": "Bagaimana Anda mengubah feedback negatif jadi positif?", "id": "Ucapkan terima kasih, tunjukkan langkah perbaikan." },
  { "en": "Cara menjaga kerahasiaan data riset & pengembangan?", "id": "Gunakan NDA, batasi akses, kontrol fisik." },
  { "en": "Bagaimana sikapmu pada kegagalan tim?", "id": "Tanggung jawab sebagai pemimpin, lindungi tim." },
  { "en": "Pentingnya 'intellectual humility' dalam memimpin?", "id": "Mengakui tidak tahu segalanya, mau belajar." },
  { "en": "Bagaimana Anda menangani dilema etis AI?", "id": "Bentuk komite etik, prioritaskan kemanusiaan." },
  { "en": "Cara Anda mengelola proyek yang kekurangan sumber daya?", "id": "Prioritaskan fitur inti, cari solusi kreatif." },
  { "en": "Bagaimana Anda membangun kembali kepercayaan setelah krisis?", "id": "Tindakan nyata, komunikasi jujur, konsisten." },
  { "en": "Sikap terhadap bawahan yang lebih populer?", "id": "Fokus pada kinerja, jangan merasa terancam." },
  { "en": "Pentingnya manajemen persepsi publik?", "id": "Persepsi seringkali menjadi realitas bagi publik." },
  { "en": "Bagaimana Anda menghadapi disrupsi dari startup?", "id": "Pelajari modelnya, akuisisi, atau berinovasi." },
  { "en": "Cara Anda membangun budaya 'remote-first'?", "id": "Percaya pada tim, fokus pada output." },
  { "en": "Bagaimana Anda memastikan keadilan dalam layanan publik?", "id": "Buat SOP jelas, audit secara berkala." },
  { "en": "Pentingnya berpikir kontrarian dalam investasi?", "id": "Melihat peluang yang tidak dilihat orang lain." },
  { "en": "Bagaimana Anda menghadapi atasan yang menyalahkanmu?", "id": "Sajikan data, jangan emosional, klarifikasi peran." },
  { "en": "Cara Anda mengelola kemitraan dengan kompetitor?", "id": "Tetapkan batasan jelas, fokus pada tujuan bersama." },
  { "en": "Bagaimana Anda membangun tim yang berani berdebat?", "id": "Hargai perbedaan pendapat, fokus pada ide." },
  { "en": "Pentingnya negosiasi dalam resolusi sengketa?", "id": "Mencari solusi damai tanpa pengadilan." },
  { "en": "Bagaimana Anda menolak permintaan tidak pantas?", "id": "Katakan tidak dengan tegas, tanpa ragu." },
  { "en": "Cara Anda membangun hubungan dengan 'influencer'?", "id": "Tawarkan nilai, bangun relasi tulus." },
  { "en": "Bagaimana Anda merancang 'leadership development program'?", "id": "Identifikasi kompetensi, gunakan berbagai metode belajar." },
  { "en": "Pentingnya data analytics dalam HR?", "id": "Membuat keputusan SDM berbasis bukti." },
  { "en": "Bagaimana Anda menangani anggota tim yang arogan?", "id": "Beri feedback tentang dampaknya pada tim." },
  { "en": "Cara Anda menerapkan 'lean manufacturing'?", "id": "Hilangkan pemborosan, fokus pada nilai pelanggan." },
  { "en": "Bagaimana Anda mengelola privasi data di era AI?", "id": "Anonimisasi data, transparansi penggunaan algoritma." },
  { "en": "Pentingnya kemampuan memimpin perubahan budaya?", "id": "Budaya adalah fondasi perilaku dan kinerja." },
  { "en": "Bagaimana Anda menghadapi kampanye negatif terorganisir?", "id": "Lawan dengan fakta, mobilisasi pendukung Anda." },
  { "en": "Cara Anda mengatasi budaya saling tidak percaya?", "id": "Mulai dari pemimpin, transparansi, tepati janji." },
  { "en": "Bagaimana Anda menanamkan 'growth mindset' pada tim?", "id": "Puji usaha dan proses, bukan hasil." },
  { "en": "Pentingnya memahami 'customer journey map'?", "id": "Melihat pengalaman pelanggan secara menyeluruh." },
  { "en": "Bagaimana Anda mengelola krisis di media sosial?", "id": "Respons cepat, akui kesalahan, tunjukkan empati." },
  { "en": "Cara Anda membangun budaya kerja yang 'agile'?", "id": "Bentuk tim kecil, iterasi cepat, adaptif." },
  { "en": "Bagaimana Anda menghadapi tuntutan dari karyawan?", "id": "Cari mediasi, jika gagal, hadapi hukum." },
  { "en": "Pentingnya kepemimpinan yang 'compassionate'?", "id": "Peduli pada tim sebagai manusia seutuhnya." },
  { "en": "Bagaimana Anda mengatasi 'analysis paralysis'?", "id": "Batasi waktu analisis, buat keputusan terbaik." },
  { "en": "Cara Anda mengelola tim 'freelancer' global?", "id": "Kontrak jelas, komunikasi rutin, hargai perbedaan." },
  { "en": "Bagaimana Anda memprioritaskan inisiatif 'well-being'?", "id": "Dengarkan kebutuhan karyawan, ukur dampaknya." },
  { "en": "Pentingnya kemampuan menyederhanakan hal kompleks?", "id": "Agar pesan mudah dipahami semua kalangan." },
  { "en": "Bagaimana Anda menangani klien yang menunggak pembayaran?", "id": "Hentikan layanan, kirim somasi, tempuh hukum." },
  { "en": "Cara Anda mencegah kelelahan digital?", "id": "Tetapkan batas jam kerja, dorong 'offline'." },
  { "en": "Bagaimana Anda membangun citra pemimpin yang rendah hati?", "id": "Akui kesalahan, dengarkan orang lain, apresiasi tim." },
  { "en": "Pentingnya memiliki mentor di luar perusahaan?", "id": "Mendapatkan perspektif objektif dan jaringan baru." },
  { "en": "Bagaimana Anda menghadapi bawahan yang tidak menghormatimu?", "id": "Tegur secara privat, tunjukkan ketegasan." },
  { "en": "Cara Anda memastikan pesan brand konsisten?", "id": "Buat panduan merek, latih semua karyawan." },
  { "en": "Bagaimana Anda memvalidasi ide sebelum investasi besar?", "id": "Lakukan riset pasar, buat prototipe, uji." },
  { "en": "Pentingnya kesadaran akan isu sosial?", "id": "Bisnis tidak bisa lepas dari masyarakat." },
  { "en": "Bagaimana Anda menangani integrasi pasca-merger?", "id": "Komunikasikan visi bersama, satukan budaya perlahan." },
  { "en": "Cara menyeimbangkan antara kontrol dan pemberdayaan?", "id": "Kontrol hasil, berdayakan cara mencapainya." },
  { "en": "Bagaimana Anda mengelola 'toxic positivity'?", "id": "Validasi perasaan negatif, fokus pada solusi." },
  { "en": "Pentingnya membangun jalur karir non-manajerial?", "id": "Menghargai para ahli teknis (spesialis)." },
  { "en": "Bagaimana Anda menghadapi dilema antara dua nilai baik?", "id": "Pilih yang paling sesuai dengan prinsip inti." },
  { "en": "Cara Anda mendorong tim untuk menantang status quo?", "id": "Tanyakan 'mengapa kita melakukannya begini?'" },
  { "en": "Bagaimana Anda memastikan keputusan mendapat 'buy-in'?", "id": "Libatkan stakeholder kunci sejak awal proses." },
  { "en": "Pentingnya memahami sentimen pasar?", "id": "Mengantisipasi pergerakan dan reaksi investor." },
  { "en": "Bagaimana Anda mengatasi bias dalam seleksi otomatis?", "id": "Audit sistem secara berkala, perbarui kriteria." },
  { "en": "Cara Anda mengelola hubungan dengan pemodal ventura?", "id": "Laporkan progres teratur, jujur soal tantangan." },
  { "en": "Bagaimana Anda memotivasi tim setelah gagal mencapai target?", "id": "Fokus pada pelajaran, tetapkan target baru." },
  { "en": "Pentingnya kepemimpinan pelayan di pemerintahan?", "id": "Mengingat bahwa posisi adalah untuk melayani." },
  { "en": "Bagaimana Anda menangani tuduhan pelecehan di kerja?", "id": "Investigasi segera, lindungi pelapor, adil." },
  { "en": "Cara Anda membuat rapat virtual lebih interaktif?", "id": "Gunakan polling, breakout rooms, papan tulis virtual." },
  { "en": "Bagaimana Anda membangun program mentoring internal?", "id": "Pasangkan mentor-mentee, berikan panduan, monitor." },
  { "en": "Pentingnya kemampuan 'non-violent communication'?", "id": "Menyampaikan kebutuhan tanpa menyalahkan orang lain." },
  { "en": "Bagaimana Anda mengkomunikasikan berita buruk ke publik?", "id": "Jadilah yang pertama memberitakan, jujur, transparan." },
  { "en": "Cara Anda mengelola proyek yang berubah-ubah?", "id": "Gunakan metodologi agile, komunikasi intensif." },
  { "en": "Bagaimana Anda menjaga optimisme tim saat resesi?", "id": "Fokus pada kekuatan internal, cari peluang." },
  { "en": "Pentingnya memberikan umpan balik yang bisa ditindaklanjuti?", "id": "Agar orang tahu langkah konkret perbaikan." },
  { "en": "Bagaimana Anda menghadapi kegagalan personal?", "id": "Maafkan diri sendiri, ambil pelajaran, bangkit." },
  { "en": "Cara Anda menciptakan proses onboarding yang berkesan?", "id": "Sambutan hangat, siapkan 'buddy', perkenalkan budaya." },
  { "en": "Bagaimana Anda memimpin tim yang sangat cerdas?", "id": "Fasilitasi, hilangkan hambatan, jangan sok tahu." },
  { "en": "Pentingnya kemampuan beradaptasi dengan hukum internasional?", "id": "Untuk ekspansi bisnis global yang aman." },
  { "en": "Bagaimana Anda menanggapi kesalahan fatal dari tim?", "id": "Fokus pada perbaikan sistem, bukan individu." },
  { "en": "Cara Anda membangun budaya sadar privasi data?", "id": "Jadikan sebagai nilai, latih, terapkan sanksi." },
  { "en": "Bagaimana Anda mengukur 'return on investment' (ROI) karyawan?", "id": "Bandingkan kontribusi dengan biaya totalnya." },
  { "en": "Pentingnya kemampuan delegasi untuk pengembangan diri?", "id": "Memberi waktu untuk fokus pada hal strategis." },
  { "en": "Bagaimana Anda menangani anggota tim yang penyendiri?", "id": "Hargai gaya kerjanya, libatkan sesuai porsinya." },
  { "en": "Cara Anda menyeimbangkan antara kecepatan dan akurasi?", "id": "Pahami konteksnya, kapan butuh cepat, kapan akurat." },
  { "en": "Bagaimana Anda mengelola konflik antar tim sales?", "id": "Gunakan aturan main jelas, kompensasi adil." },
  { "en": "Pentingnya berpikir 'infinite game' dalam bisnis?", "id": "Fokus pada keberlanjutan, bukan kemenangan sesaat." },
  { "en": "Bagaimana Anda mengatasi bias dalam promosi jabatan?", "id": "Gunakan kriteria jelas, libatkan panel penilai." },
  { "en": "Cara Anda mengelola tim Gen X?", "id": "Beri otonomi, hargai keseimbangan kerja-hidup." },
  { "en": "Bagaimana Anda memastikan transfer pengetahuan efektif?", "id": "Gunakan sistem, mentoring, dan dokumentasi." },
  { "en": "Pentingnya 'platform thinking' di era digital?", "id": "Membangun ekosistem, bukan hanya produk." },
  { "en": "Bagaimana Anda menangani proyek yang kehilangan momentum?", "id": "Re-evaluasi tujuan, suntikkan energi baru." },
  { "en": "Cara Anda menciptakan budaya 'pre-mortem'?", "id": "Sebelum proyek, bayangkan gagal, cari penyebabnya." },
  { "en": "Bagaimana Anda memastikan suara minoritas didengar?", "id": "Tunjuk 'devil's advocate', minta pendapat langsung." },
  { "en": "Pentingnya ketangguhan dalam menghadapi disrupsi industri?", "id": "Kemampuan untuk berputar haluan dengan cepat." },
  { "en": "Bagaimana Anda menangani perubahan algoritma Google/sosmed?", "id": "Analisis dampaknya, sesuaikan strategi konten." },
  { "en": "Cara Anda membangun reputasi sebagai pemimpin pemikir?", "id": "Tulis artikel, bicara di seminar, bagikan ide." },
  { "en": "Bagaimana Anda mengelola tim yang mengalami 'change fatigue'?", "id": "Pilih prioritas perubahan, komunikasikan kemajuan." },
  { "en": "Pentingnya 'human-centered design' dalam layanan?", "id": "Merancang solusi dari sudut pandang pengguna." },
  { "en": "Bagaimana Anda menghadapi tekanan dari pemegang saham minoritas?", "id": "Dengarkan masukannya, jelaskan strategi perusahaan." },
  { "en": "Cara Anda memisahkan ' causation' dari 'correlation'?", "id": "Lakukan eksperimen, cari mekanisme penyebab." },
  { "en": "Bagaimana Anda memastikan rencana darurat (BCP) berfungsi?", "id": "Lakukan simulasi dan uji coba rutin." },
  { "en": "Pentingnya kepemimpinan visioner di masa sulit?", "id": "Memberi harapan dan arah yang jelas." },
  { "en": "Bagaimana Anda mengelola sesi tanya jawab yang 'hostile'?", "id": "Tetap tenang, jawab dengan data, akui batasan." },
  { "en": "Cara Anda menangani anggota tim yang tidak mau berkembang?", "id": "Jelaskan dampaknya, tawarkan bantuan, beri konsekuensi." },
  { "en": "Bagaimana Anda membangun kemitraan dengan startup?", "id": "Tawarkan sumber daya, jangan hambat kelincahannya." },
  { "en": "Pentingnya manajemen merek di pasar global?", "id": "Adaptasi pesan dengan tetap menjaga esensi." },
  { "en": "Bagaimana Anda memimpin saat pasar tidak menentu?", "id": "Fokus pada fundamental, tetap fleksibel, komunikatif." },
  { "en": "Pentingnya 'impact investing' saat ini?", "id": "Mencari keuntungan finansial dan dampak sosial." },
  { "en": "Menghadapi rekan yang selalu mencari muka?", "id": "Fokus pada hasil kerja Anda sendiri." },
  { "en": "Bagaimana Anda memulihkan kepercayaan pelanggan?", "id": "Akui kesalahan, perbaiki, berikan kompensasi." },
  { "en": "Cara menjaga kerahasiaan saat investigasi internal?", "id": "Libatkan pihak terbatas, jaga dokumentasi aman." },
  { "en": "Bagaimana sikapmu pada kegagalan strategis?", "id": "Analisis mendalam, putar haluan, komunikasikan pelajaran." },
  { "en": "Pentingnya 'systems thinking' bagi pemimpin?", "id": "Memahami keterkaitan antar bagian dalam sistem." },
  { "en": "Bagaimana Anda menangani bias dalam algoritma?", "id": "Audit rutin, gunakan data set beragam." },
  { "en": "Cara mengelola proyek dengan dana tak terbatas?", "id": "Tetap fokus pada tujuan, hindari pemborosan." },
  { "en": "Bagaimana Anda memimpin tim pasca-kegagalan besar?", "id": "Fokus pada pemulihan, bangun kembali kepercayaan." },
  { "en": "Sikap terhadap bawahan yang ingin jadi pengusaha?", "id": "Dukung, mungkin bisa jadi mitra nanti." },
  { "en": "Pentingnya manajemen narasi di media?", "id": "Membentuk cara publik memandang isu." },
  { "en": "Bagaimana Anda menghadapi 'copycat competitor'?", "id": "Terus berinovasi, perkuat merek Anda." },
  { "en": "Cara membangun budaya kerja berbasis kepercayaan?", "id": "Transparan, konsisten, berdayakan, jangan micro-manage." },
  { "en": "Bagaimana Anda memastikan layanan publik mudah diakses?", "id": "Desain universal, sediakan berbagai kanal." },
  { "en": "Pentingnya berpikir dalam 'skenario masa depan'?", "id": "Mempersiapkan organisasi untuk berbagai kemungkinan." },
  { "en": "Bagaimana Anda menghadapi atasan yang tidak konsisten?", "id": "Minta arahan tertulis, konfirmasi setiap keputusan." },
  { "en": "Cara mengelola 'joint venture' yang sukses?", "id": "Struktur jelas, tujuan sama, komunikasi terbuka." },
  { "en": "Bagaimana Anda membangun tim yang tangguh mentalnya?", "id": "Latih hadapi tekanan, beri dukungan psikologis." },
  { "en": "Pentingnya negosiasi dalam M&A (Merger & Akuisisi)?", "id": "Menentukan valuasi dan syarat yang adil." },
  { "en": "Bagaimana Anda menolak permintaan dari otoritas?", "id": "Jelaskan dasar hukum, tawarkan dialog." },
  { "en": "Cara membangun hubungan dengan komunitas akademis?", "id": "Sponsori riset, rekrut magang, adakan seminar." },
  { "en": "Bagaimana Anda merancang program 'fast track'?", "id": "Seleksi ketat, berikan tantangan, mentoring intensif." },
  { "en": "Pentingnya 'people analytics' untuk strategi bisnis?", "id": "Memahami talenta sebagai penggerak utama bisnis." },
  { "en": "Bagaimana Anda menangani anggota tim yang sinis?", "id": "Pahami sumber sinismenya, ajak bicara privat." },
  { "en": "Cara Anda menerapkan 'total quality management' (TQM)?", "id": "Fokus pelanggan, perbaikan terus-menerus, libatkan semua." },
  { "en": "Bagaimana Anda mengelola etika 'big data'?", "id": "Transparansi penggunaan, anonimisasi, tujuan jelas." },
  { "en": "Pentingnya kemampuan memimpin perubahan radikal?", "id": "Untuk bertahan di industri yang disruptif." },
  { "en": "Bagaimana Anda menghadapi 'troll farm'?", "id": "Jangan terpancing, lawan dengan data, laporkan." },
  { "en": "Cara mengatasi budaya menyalahkan (blame culture)?", "id": "Fokus pada solusi, bukan siapa yang salah." },
  { "en": "Bagaimana Anda menanamkan pola pikir 'eksperimental'?", "id": "Buat hipotesis, uji, ukur, pelajari." },
  { "en": "Pentingnya memahami 'Net Promoter Score' (NPS)?", "id": "Mengukur loyalitas dan kepuasan pelanggan." },
  { "en": "Bagaimana Anda mengelola krisis global?", "id": "Bentuk tim krisis, koordinasi antar negara." },
  { "en": "Cara membangun budaya kerja yang 'purpose-driven'?", "id": "Hubungkan pekerjaan sehari-hari dengan tujuan mulia." },
  { "en": "Bagaimana Anda menghadapi gugatan 'class action'?", "id": "Tim legal kuat, komunikasi publik terkontrol." },
  { "en": "Pentingnya kepemimpinan yang 'quiet' (pendiam)?", "id": "Memimpin dengan tindakan, bukan banyak bicara." },
  { "en": "Bagaimana Anda mengatasi 'groupthink' dalam tim?", "id": "Tunjuk 'devil's advocate', dorong pendapat berbeda." },
  { "en": "Cara mengelola tim dengan perbedaan budaya kuat?", "id": "Edukasi budaya, cari nilai-nilai universal." },
  { "en": "Bagaimana Anda memprioritaskan anggaran 'well-being'?", "id": "Survei kebutuhan karyawan, ukur ROI produktivitas." },
  { "en": "Pentingnya kemampuan 'data storytelling'?", "id": "Mengubah data menjadi narasi yang menarik." },
  { "en": "Bagaimana Anda menangani klien yang tidak pernah puas?", "id": "Tetapkan batasan, dokumentasikan kesepakatan." },
  { "en": "Cara mencegah 'meeting fatigue' di era hybrid?", "id": "Tentukan tujuan jelas, tidak semua butuh rapat." },
  { "en": "Bagaimana membangun citra pemimpin yang otentik?", "id": "Jadilah diri sendiri, konsisten, akui kelemahan." },
  { "en": "Pentingnya memiliki 'reverse mentor'?", "id": "Belajar dari generasi yang lebih muda." },
  { "en": "Bagaimana menghadapi bawahan yang ingin jabatanmu?", "id": "Jadikan sebagai kandidat suksesor, bimbing dia." },
  { "en": "Cara memastikan 'omnichannel' experience konsisten?", "id": "Integrasikan data pelanggan di semua kanal." },
  { "en": "Bagaimana Anda memvalidasi sebuah teknologi baru?", "id": "Uji coba skala kecil, ukur dampak bisnis." },
  { "en": "Pentingnya kesadaran akan rantai pasok etis?", "id": "Memastikan tidak ada pelanggaran HAM/lingkungan." },
  { "en": "Bagaimana Anda menangani de-merger atau spin-off?", "id": "Rencanakan dengan matang, komunikasikan ke stakeholder." },
  { "en": "Cara menyeimbangkan antara delegasi dan akuntabilitas?", "id": "Delegasikan tugas, bukan tanggung jawab akhir." },
  { "en": "Bagaimana Anda mengelola karyawan yang 'checked out'?", "id": "Cari tahu penyebabnya, tawarkan tantangan baru." },
  { "en": "Pentingnya membangun jalur karir ganda (dual career)?", "id": "Memberi pilihan antara jalur manajerial/spesialis." },
  { "en": "Bagaimana Anda menghadapi dilema antara dua kerugian?", "id": "Pilih kerugian terkecil, mitigasi dampaknya." },
  { "en": "Cara mendorong tim untuk selalu ingin tahu?", "id": "Rayakan pertanyaan, bukan hanya jawaban." },
  { "en": "Bagaimana Anda memastikan keputusan tidak bias?", "id": "Gunakan data, libatkan tim beragam, tunda." },
  { "en": "Pentingnya memahami perilaku investor ritel?", "id": "Mereka bisa menggerakkan pasar secara kolektif." },
  { "en": "Bagaimana Anda mengatasi 'algorithmic bias'?", "id": "Gunakan data seimbang, lakukan audit eksternal." },
  { "en": "Cara mengelola hubungan dengan dewan komisaris?", "id": "Transparansi penuh, laporan rutin, jangan sembunyikan masalah." },
  { "en": "Bagaimana Anda memotivasi tim di industri menurun?", "id": "Cari ceruk pasar baru, fokus efisiensi." },
  { "en": "Pentingnya kepemimpinan situasional di proyek?", "id": "Gaya memimpin disesuaikan dengan fase proyek." },
  { "en": "Bagaimana Anda menangani kebocoran informasi strategis?", "id": "Investigasi sumber, perkuat keamanan, siapkan respons." },
  { "en": "Cara membuat 'town hall meeting' lebih engaging?", "id": "Sesi Q&A anonim, polling, tampilkan karyawan." },
  { "en": "Bagaimana membangun program 'on-the-job training'?", "id": "Strukturkan modul, tunjuk mentor, evaluasi berkala." },
  { "en": "Pentingnya kemampuan komunikasi krisis?", "id": "Cepat, akurat, empatik, dan bertanggung jawab." },
  { "en": "Bagaimana Anda mengkomunikasikan kegagalan ke dewan?", "id": "Jujur, fokus pada pelajaran, usulkan solusi." },
  { "en": "Cara mengelola proyek dengan dependensi tinggi?", "id": "Petakan dependensi, komunikasi intensif antar tim." },
  { "en": "Bagaimana Anda menjaga optimisme di tengah PHK?", "id": "Fokus pada yang bertahan, komunikasikan arah baru." },
  { "en": "Pentingnya memberikan umpan balik konstruktif?", "id": "Fokus pada perilaku, bukan pribadi orangnya." },
  { "en": "Bagaimana Anda menghadapi kegagalan di depan keluarga?", "id": "Jujur, minta dukungan, tunjukkan semangat bangkit." },
  { "en": "Cara menciptakan proses rekrutmen yang cepat?", "id": "Otomatisasi screening, penjadwalan wawancara efisien." },
  { "en": "Bagaimana Anda memimpin tim sales berkinerja tinggi?", "id": "Berikan otonomi, kompensasi menarik, tantangan." },
  { "en": "Pentingnya kemampuan beradaptasi dengan pasar baru?", "id": "Riset budaya lokal, modifikasi produk/layanan." },
  { "en": "Bagaimana Anda menanggapi kesalahan informasi media?", "id": "Kirim hak jawab, berikan data benar." },
  { "en": "Cara membangun budaya inovasi dari bawah?", "id": "Adakan kompetisi ide, berikan dana eksperimen." },
  { "en": "Bagaimana Anda mengukur 'social return on investment'?", "id": "Monetisasi dampak sosial yang diciptakan." },
  { "en": "Pentingnya kemampuan delegasi untuk suksesi?", "id": "Mempersiapkan calon pemimpin dengan tanggung jawab." },
  { "en": "Bagaimana Anda menangani anggota tim yang 'drama queen'?", "id": "Fokuskan pembicaraan pada fakta dan pekerjaan." },
  { "en": "Cara menyeimbangkan antara personalisasi dan privasi?", "id": "Minta izin, beri kontrol pada pengguna." },
  { "en": "Bagaimana Anda mengelola konflik antar pendiri?", "id": "Gunakan mediator, kembali ke visi awal." },
  { "en": "Pentingnya berpikir 'game theory' dalam strategi?", "id": "Memprediksi langkah kompetitor dan meresponsnya." },
  { "en": "Bagaimana Anda mengatasi bias dalam penilaian talenta?", "id": "Gunakan '9-box grid', kalibrasi antar manajer." },
  { "en": "Cara mengelola tim dengan anggota berkebutuhan khusus?", "id": "Sediakan akomodasi, fokus pada kekuatan mereka." },
  { "en": "Bagaimana Anda memastikan transfer tacit knowledge?", "id": "Program mentoring, magang, 'shadowing'." },
  { "en": "Pentingnya 'API economy' bagi pertumbuhan bisnis?", "id": "Memungkinkan integrasi dan inovasi lebih cepat." },
  { "en": "Bagaimana Anda menangani proyek yang kehabisan dana?", "id": "Cari dana tambahan, atau kurangi cakupan." },
  { "en": "Cara menciptakan budaya 'psychological safety'?", "id": "Pemimpin mengakui kesalahan, hargai semua pendapat." },
  { "en": "Bagaimana Anda memastikan semua agenda rapat tercapai?", "id": "Alokasikan waktu per agenda, fasilitasi aktif." },
  { "en": "Pentingnya ketangguhan dalam menghadapi penolakan?", "id": "Belajar dari penolakan, coba lagi lebih baik." },
  { "en": "Bagaimana Anda menangani perubahan regulasi mendadak?", "id": "Bentuk tim gugus tugas, analisis dampak." },
  { "en": "Cara membangun reputasi sebagai pemimpin yang adil?", "id": "Konsisten dalam aturan, tidak pilih kasih." },
  { "en": "Bagaimana Anda mengelola tim saat ada anggota sakit parah?", "id": "Tunjukkan dukungan, redistribusi beban kerja adil." },
  { "en": "Pentingnya 'servant leadership' dalam tim kreatif?", "id": "Menghilangkan hambatan agar mereka bisa berkarya." },
  { "en": "Bagaimana Anda menghadapi tekanan dari aktivis lingkungan?", "id": "Buka data, tunjukkan komitmen, ajak berdialog." },
  { "en": "Cara memisahkan sinyal penting dari 'noise'?", "id": "Fokus pada metrik kunci, jangan terdistraksi." },
  { "en": "Bagaimana Anda memastikan eksekusi strategi berhasil?", "id": "Terjemahkan jadi aksi, monitor, beri insentif." },
  { "en": "Pentingnya kepemimpinan yang tenang saat krisis?", "id": "Memberi rasa aman dan arah bagi tim." },
  { "en": "Bagaimana Anda mengelola sesi Q&A dengan investor?", "id": "Antisipasi pertanyaan, siapkan data, jawab lugas." },
  { "en": "Cara menangani anggota tim yang takut perubahan?", "id": "Jelaskan keuntungannya bagi mereka secara personal." },
  { "en": "Bagaimana membangun kemitraan dengan pemerintah daerah?", "id": "Pahami kebutuhan daerah, tawarkan solusi sinergis." },
  { "en": "Bagaimana Anda memimpin di era 'post-truth'?", "id": "Berpegang pada data, bangun kepercayaan, transparan." },
  { "en": "Pentingnya 'stakeholder capitalism' sekarang?", "id": "Bisnis harus melayani semua, bukan pemegang saham." },
  { "en": "Menghadapi rekan yang selalu setuju (yes-man)?", "id": "Minta pendapat kritisnya secara langsung." },
  { "en": "Bagaimana Anda memenangkan kembali pelanggan yang kecewa?", "id": "Minta maaf tulus, perbaiki, beri bonus." },
  { "en": "Cara menjaga kerahasiaan dalam 'due diligence'?", "id": "Gunakan 'virtual data room' dengan akses terbatas." },
  { "en": "Bagaimana sikapmu pada kegagalan akuisisi?", "id": "Lakukan evaluasi, pelajari kesalahan, move on." },
  { "en": "Pentingnya 'quantum leadership' di masa depan?", "id": "Melihat realitas sebagai potensi, bukan kepastian." },
  { "en": "Bagaimana Anda menangani 'ethical fading'?", "id": "Ingatkan kembali nilai-nilai, perkuat pengawasan." },
  { "en": "Cara mengelola proyek dengan ketidakpastian tinggi?", "id": "Gunakan pendekatan iteratif, adaptasi cepat." },
  { "en": "Bagaimana Anda memimpin tim setelah skandal?", "id": "Ambil tanggung jawab, komunikasikan perbaikan." },
  { "en": "Sikap terhadap bawahan yang mengkritik di publik?", "id": "Ajak bicara privat, pahami motifnya." },
  { "en": "Pentingnya manajemen 'employer branding'?", "id": "Menarik dan mempertahankan talenta terbaik." },
  { "en": "Bagaimana Anda menghadapi 'zombie company'?", "id": "Restrukturisasi utang, cari model bisnis baru." },
  { "en": "Cara membangun budaya kerja 'hybrid' yang adil?", "id": "Kesempatan sama untuk onsite dan remote." },
  { "en": "Bagaimana Anda memastikan layanan pemerintah berpusat pada warga?", "id": "Libatkan warga dalam perancangan layanan." },
  { "en": "Pentingnya berpikir 'second-order' dalam keputusan?", "id": "Memikirkan dampak dari dampak sebuah keputusan." },
  { "en": "Bagaimana Anda menghadapi atasan yang 'gaslighting'?", "id": "Catat interaksi, cari saksi, laporkan." },
  { "en": "Cara mengelola 'platform ecosystem' yang sehat?", "id": "Buat aturan main adil bagi semua mitra." },
  { "en": "Bagaimana Anda membangun tim yang anti-rapuh (antifragile)?", "id": "Tumbuh lebih kuat dari guncangan." },
  { "en": "Pentingnya negosiasi dalam 'corporate restructuring'?", "id": "Menentukan nasib perusahaan dan karyawan." },
  { "en": "Bagaimana Anda menolak permintaan dari politisi?", "id": "Berpegang pada aturan, jelaskan risiko hukum." },
  { "en": "Cara membangun hubungan dengan komunitas 'open source'?", "id": "Berkontribusi aktif, jangan hanya mengambil." },
  { "en": "Bagaimana Anda merancang program 'reverse mentoring'?", "id": "Pasangkan junior dengan senior, topik spesifik." },
  { "en": "Pentingnya 'talent intelligence' bagi HR?", "id": "Memetakan pasar talenta untuk rekrutmen strategis." },
  { "en": "Bagaimana Anda menangani anggota tim yang 'quiet quitting'?", "id": "Cari tahu penyebabnya, tingkatkan 'engagement'." },
  { "en": "Cara Anda menerapkan 'data governance'?", "id": "Tetapkan pemilik data, kebijakan, dan standar." },
  { "en": "Bagaimana Anda mengelola etika 'persuasive technology'?", "id": "Hindari manipulasi, berdayakan pilihan pengguna." },
  { "en": "Pentingnya kemampuan memimpin saat disrupsi sosial?", "id": "Menavigasi perusahaan melewati perubahan nilai masyarakat." },
  { "en": "Bagaimana Anda menghadapi 'disinformation campaign'?", "id": "Bekerja sama dengan 'fact-checker', transparan." },
  { "en": "Cara mengatasi budaya 'fear of failure'?", "id": "Pisahkan kegagalan cerdas dari kesalahan bodoh." },
  { "en": "Bagaimana Anda menanamkan pola pikir 'lifelong learning'?", "id": "Sediakan sumber belajar, beri waktu, hargai." },
  { "en": "Pentingnya memahami 'Jobs-to-be-Done' (JTBD)?", "id": "Memahami 'mengapa' pelanggan 'menyewa' produkmu." },
  { "en": "Bagaimana Anda mengelola krisis kesehatan mental karyawan?", "id": "Sediakan akses EAP, latih manajer, destigmatisasi." },
  { "en": "Cara membangun budaya kerja berorientasi pada tujuan?", "id": "Gunakan OKR, hubungkan tugas dengan misi." },
  { "en": "Bagaimana Anda menghadapi tuntutan aktivis pemegang saham?", "id": "Dengarkan, komunikasikan strategi, cari titik temu." },
  { "en": "Pentingnya kepemimpinan paradoksikal (paradoxical leadership)?", "id": "Menyeimbangkan tuntutan yang saling bertentangan." },
  { "en": "Bagaimana Anda mengatasi bias dalam pengambilan keputusan tim?", "id": "Gunakan teknik seperti 'premortem' atau 'devil's advocate'." },
  { "en": "Cara mengelola 'Decentralized Autonomous Organization' (DAO)?", "id": "Fasilitasi konsensus, bukan memberi perintah." },
  { "en": "Bagaimana Anda memprioritaskan investasi pada SDM?", "id": "Fokus pada peran krusial dan 'high-potential'." },
  { "en": "Pentingnya kemampuan komunikasi naratif?", "id": "Membingkai fakta dalam cerita yang menggugah." },
  { "en": "Bagaimana Anda menangani klien yang 'toxic'?", "id": "Jika tidak bisa diperbaiki, lepaskan." },
  { "en": "Cara mencegah 'burnout' di lingkungan 'always-on'?", "id": "Contohkan batasan, hormati waktu istirahat." },
  { "en": "Bagaimana membangun citra pemimpin yang dapat didekati?", "id": "Praktikkan 'management by walking around'." },
  { "en": "Pentingnya memiliki 'learning budget' pribadi?", "id": "Berinvestasi pada pengembangan diri secara mandiri." },
  { "en": "Bagaimana menghadapi bawahan yang punya 'side hustle'?", "id": "Selama tidak konflik, dukung kewirausahaannya." },
  { "en": "Cara memastikan 'brand purpose' otentik?", "id": "Harus tercermin dalam setiap tindakan perusahaan." },
  { "en": "Bagaimana Anda memvalidasi 'product-market fit'?", "id": "Pelanggan mau membayar dan merekomendasikan." },
  { "en": "Pentingnya kesadaran akan 'supply chain transparency'?", "id": "Melacak produk dari hulu ke hilir." },
  { "en": "Bagaimana Anda menangani integrasi budaya pasca akuisisi?", "id": "Pilih budaya terbaik, komunikasikan, konsisten." },
  { "en": "Cara menyeimbangkan antara 'exploration' dan 'exploitation'?", "id": "Alokasikan sumber daya untuk bisnis baru & lama." },
  { "en": "Bagaimana Anda mengelola karyawan yang kehilangan motivasi?", "id": "Diskusikan aspirasi, cari peran yang cocok." },
  { "en": "Pentingnya membangun 'T-shaped employees'?", "id": "Ahli di satu bidang, paham bidang lain." },
  { "en": "Bagaimana Anda menghadapi dilema antara dua budaya?", "id": "Ambil yang terbaik dari keduanya." },
  { "en": "Cara mendorong tim untuk 'unlearn' dan 'relearn'?", "id": "Tantang asumsi lama, hargai eksperimen baru." },
  { "en": "Bagaimana Anda memastikan keputusan tidak emosional?", "id": "Tunda keputusan, gunakan 'checklist', minta pendapat." },
  { "en": "Pentingnya memahami 'behavioral economics'?", "id": "Memahami bagaimana orang benar-benar membuat keputusan." },
  { "en": "Bagaimana Anda mengatasi bias dalam data historis?", "id": "Sertakan data baru, koreksi secara manual." },
  { "en": "Cara mengelola hubungan dengan investor aktivis?", "id": "Dengarkan, tapi jangan korbankan visi jangka panjang." },
  { "en": "Bagaimana Anda memotivasi tim di tengah pivot bisnis?", "id": "Jelaskan 'mengapa'-nya, tunjukkan peluang baru." },
  { "en": "Pentingnya kepemimpinan yang 'sensemaking'?", "id": "Membantu tim memahami dunia yang kompleks." },
  { "en": "Bagaimana Anda menangani kebocoran data pelanggan?", "id": "Beritahu pelanggan, tawarkan perlindungan, perbaiki." },
  { "en": "Cara membuat 'shareholder meeting' tidak membosankan?", "id": "Fokus pada visi, tunjukkan demo produk." },
  { "en": "Bagaimana membangun program 'job rotation' efektif?", "id": "Pilih peserta tepat, siapkan tujuan jelas." },
  { "en": "Pentingnya kemampuan komunikasi antar budaya?", "id": "Menghindari kesalahpahaman, membangun kepercayaan global." },
  { "en": "Bagaimana Anda mengkomunikasikan 'pivot' strategi ke investor?", "id": "Sajikan data pendukung, tunjukkan potensi barunya." },
  { "en": "Cara mengelola proyek 'moonshot'?", "id": "Beri kebebasan, lindungi dari tekanan, sabar." },
  { "en": "Bagaimana Anda menjaga optimisme pribadi saat gagal?", "id": "Ingat ini sementara, fokus pada pelajaran." },
  { "en": "Pentingnya memberikan umpan balik yang 'feedforward'?", "id": "Fokus pada masa depan, bukan masa lalu." },
  { "en": "Bagaimana Anda menghadapi kegagalan di depan mentor?", "id": "Jujur, minta nasihat, tunjukkan kemauan belajar." },
  { "en": "Cara menciptakan proses seleksi yang memprediksi kinerja?", "id": "Gunakan tes kerja, studi kasus, wawancara terstruktur." },
  { "en": "Bagaimana Anda memimpin tim 'data scientist'?", "id": "Beri masalah menarik, sediakan data bersih." },
  { "en": "Pentingnya kemampuan beradaptasi dengan 'metaverse'?", "id": "Memahami potensi platform interaksi baru." },
  { "en": "Bagaimana Anda menanggapi tuduhan 'greenwashing'?", "id": "Sajikan data audit pihak ketiga." },
  { "en": "Cara membangun budaya 'intrapreneurship'?", "id": "Beri otonomi, sumber daya, dan insentif." },
  { "en": "Bagaimana Anda mengukur kebahagiaan karyawan?", "id": "Survei anonim, analisis data absensi." },
  { "en": "Pentingnya kemampuan delegasi untuk 'empowerment'?", "id": "Memberi kepercayaan untuk tumbuh dan berkembang." },
  { "en": "Bagaimana Anda menangani anggota tim yang 'gatekeeper'?", "id": "Tunjukkan pentingnya berbagi informasi untuk tim." },
  { "en": "Cara menyeimbangkan antara intuisi dan data?", "id": "Intuisi untuk hipotesis, data untuk validasi." },
  { "en": "Bagaimana Anda mengelola persaingan internal yang sehat?", "id": "Fokus pada target tim, bukan individu." },
  { "en": "Pentingnya berpikir 'ecosystem' dalam bisnis?", "id": "Kesuksesan Anda bergantung pada mitra lain." },
  { "en": "Bagaimana Anda mengatasi bias dalam 'performance review'?", "id": "Gunakan 'calibration meeting' antar manajer." },
  { "en": "Cara mengelola tim yang terdiri dari 'solo player'?", "id": "Berikan proyek individu, ciptakan tujuan bersama." },
  { "en": "Bagaimana Anda memastikan 'knowledge management' berjalan?", "id": "Jadikan bagian dari KPI, gunakan platform mudah." },
  { "en": "Pentingnya 'digital twin' dalam industri?", "id": "Simulasi proses untuk optimasi dan prediksi." },
  { "en": "Bagaimana Anda menangani proyek yang tidak disetujui atasan?", "id": "Kumpulkan lebih banyak data, presentasikan kembali." },
  { "en": "Cara menciptakan budaya 'blameless postmortem'?", "id": "Fokus pada 'apa' dan 'bagaimana', bukan 'siapa'." },
  { "en": "Bagaimana Anda memastikan rapat inklusif?", "id": "Kirim agenda, minta pendapat semua orang." },
  { "en": "Pentingnya ketangguhan dalam membangun bisnis baru?", "id": "Kemampuan untuk bangkit dari banyak penolakan." },
  { "en": "Bagaimana Anda menangani perubahan kebijakan pemerintah tiba-tiba?", "id": "Bentuk tim respons, lobi, adaptasi cepat." },
  { "en": "Cara membangun reputasi sebagai pemimpin yang visioner?", "id": "Artikulasikan masa depan yang menarik." },
  { "en": "Bagaimana Anda mengelola tim saat ada isu kesehatan global?", "id": "Prioritaskan kesehatan, fleksibel, komunikasikan terus." },
  { "en": "Pentingnya 'ethical AI' framework?", "id": "Panduan untuk mengembangkan AI yang bertanggung jawab." },
  { "en": "Bagaimana Anda menghadapi tekanan untuk melanggar privasi?", "id": "Pegang teguh prinsip, edukasi soal risikonya." },
  { "en": "Cara memisahkan tren sesaat dari perubahan permanen?", "id": "Lihat data jangka panjang, pahami pendorongnya." },
  { "en": "Bagaimana Anda memastikan strategi diterjemahkan ke aksi?", "id": "Gunakan OKR, komunikasikan ke semua level." },
  { "en": "Pentingnya kepemimpinan yang adaptif (adaptive leadership)?", "id": "Membantu tim menavigasi tantangan tak terduga." },
  { "en": "Bagaimana Anda mengelola sesi investor yang sulit?", "id": "Tetap tenang, kuasai data, akui tantangan." },
  { "en": "Cara menangani anggota tim yang menolak belajar?", "id": "Jelaskan relevansinya dengan masa depan mereka." },
  { "en": "Bagaimana membangun kemitraan 'public-private-people'?", "id": "Libatkan pemerintah, swasta, dan komunitas." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
