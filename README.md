# MK06 Susun Atur Mesra Peranti Mudah Alih & Case Study

Nama: Nor Erisya Binti Norazam Shah
Kelas: DIT2F

## Bahagian 3: Latihan Formatif

### Soalan 1
Mengapakah jadual data standard HTML tanpa pembalut .table-responsive boleh merosakkan pengalaman pengguna pada skrin telefon pintar?

Jadual data yang mempunyai banyak lajur adalah lebih lebar daripada skrin telefon pintar. Tanpa pembalut .table-responsive, jadual tersebut akan melimpah keluar dari lebar skrin dan menyebabkan keseluruhan laman boleh ditatal ke kiri dan ke kanan, teks menjadi sempit dan sukar dibaca, serta susun atur laman rosak. Dengan membungkus jadual dalam elemen berkelas .table-responsive, hanya bahagian jadual sahaja yang mempunyai palang tatalan mendatar yang lancar, manakala susun atur keseluruhan laman kekal kemas dan tidak terjejas.

    <div class="table-responsive">
        <table class="table table-hover table-striped">
            <!-- kandungan jadual -->
        </table>
    </div>

### Soalan 2
Bagaimanakah anda menetapkan butang borang carian supaya selebar 100% pada telefon pintar tetapi kembali kepada saiz butang normal pada komputer riba?

Butang tersebut diletakkan di dalam bekas berkelas d-grid d-md-block. Pada telefon pintar, d-grid menjadikan butang selebar 100% bekasnya supaya mudah disentuh dengan jari. Apabila lebar skrin mencapai breakpoint md (768px) ke atas seperti pada komputer riba, d-md-block mengembalikan bekas kepada paparan block biasa, jadi butang kembali kepada saiz normalnya, iaitu lebar mengikut teks butang, bukan mengikut lebar lajur.

    <div class="col-12 col-md-4 d-grid d-md-block">
        <button type="submit" class="btn btn-primary">Cari Rekod</button>
    </div>

## Bahagian 2: Kod Atur Cara Rujukan

Jadual dan borang responsif untuk peranti mudah alih telah dibina dalam fail index.html. Borang carian menggunakan kad (card), input-group, form-control dan butang btn btn-primary dalam susun atur col-12 col-md-8 dan col-12 col-md-4. Jadual senarai pelajar pula dibungkus dengan .table-responsive dan menggunakan kelas table, table-hover, table-striped, text-nowrap serta badge untuk status kehadiran.

## Bahagian 4: Case Study

Case Study ialah pentaksiran berasingan secara berkumpulan 3 hingga 4 orang, 40 markah (20%), CLO2, meliputi Topik 1.1 hingga 1.2 dan 2.1 hingga 2.4. Kes yang dikaji ialah Teratai Batik, sebuah perniagaan rekaan yang laman webnya tidak mesra telefon, sukar dibaca dan sukar diselenggara. Aktiviti yang terlibat ialah dua sesi perbincangan yang dicatat dalam Discussion Log, satu konsultasi kes selama 10 minit bersama pensyarah, dan satu laporan kumpulan dalam bentuk PDF sebanyak 8 hingga 12 muka surat tidak termasuk lampiran, yang perlu diserahkan selewat-lewatnya pada akhir Minggu Kuliah 7 atau pada tarikh yang ditetapkan oleh pensyarah.