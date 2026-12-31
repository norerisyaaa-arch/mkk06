### Soalan 2
Bagaimanakah anda menetapkan butang borang carian supaya selebar 100% pada telefon pintar tetapi kembali kepada saiz butang normal pada komputer riba?

Butang tersebut diletakkan di dalam bekas berkelas d-grid d-md-block. Pada telefon pintar, d-grid menjadikan butang selebar 100% bekasnya supaya mudah disentuh dengan jari. Apabila lebar skrin mencapai breakpoint md (768px) ke atas seperti pada komputer riba, d-md-block mengembalikan bekas kepada paparan block biasa, jadi butang kembali kepada saiz normalnya, iaitu lebar mengikut teks butang, bukan mengikut lebar lajur.

```html
<div class="col-12 col-md-4 d-grid d-md-block">
    <button type="submit" class="btn btn-primary">Cari Rekod</button>
</div>