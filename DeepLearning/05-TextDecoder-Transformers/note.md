# Recurrent Neural Network and Attention Mechanism

**RNN** -> dipake sebelum ada paper 'Attention is All You Need'  
**Sequencing** -> biar data bisa tetep punya pengaruh di bagian berikutnya (kayak predict bola, gabisa cuman pake titik sekarang, harus liat pola pergerakan)

**Input gate** -> buat masukin apa yang penting  
**Output gate** -> buat ngebuang memori dah gak kepake

**Encoder**: ngebikin summary dari suatu data dalam bentuk angka  
**Decoder**: ambil summary, diubah ke bentuk baru  
contoh: translate dari english ke indonesia

**Attention** -> ngasih atensi ke bagian tertentu untuk bedain bagian yang penting atau tidak

### Bahdanau Attention  
metode utk  kalkulasi attention  
$ v^T_a tanh(W_as_{t-1}+U_ah_i)$