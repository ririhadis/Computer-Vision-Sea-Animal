# Computer Vision Sea Animal

English Version
---
The diversity of marine animals underwater brings its own sense of wonder. This project was created to introduce machines to marine animals underwater. This project can be used to identify the name of the given aquatic animal type.
**DataSet**
The dataset in this project uses an image dataset with a total of 13,711 images across 23 classes. Here is the class breakdown in the dataset:

| Category             | Number of Images |
|----------------------|------------------|
| Clams                | 497              |
| Corals               | 500              |
| Crabs                | 499              |
| Dolphin              | 782              |
| Eel                  | 497              |
| Fish                 | 494              |
| Jelly Fish           | 845              |
| Lobster              | 499              |
| Nudibranchs          | 500              |
| Octopus              | 562              |
| Otter                | 500              |
| Penguin              | 482              |
| Puffers              | 531              |
| Sea Rays             | 517              |
| Sea Urchins          | 579              |
| Seahorse             | 478              |
| Seal                 | 414              |
| Sharks               | 590              |
| Shrimp               | 488              |
| Squid                | 483              |
| Starfish             | 499              |
| Turtle_Tortoise      | 1903             |
| Whale                | 572              |

with a total of 73 unique shape variations and RGB *(Red, Green, Blue)* color channels.

**Data Preparation** is carried out to prepare the image data so it can be processed using a suitable model. Here are the data preparation steps performed:
1. downloading image files from the website
2. renaming files according to the folder along with the image sequence number
3. splitting the data into training, validation, and test images with a ratio of 80% training images, 10% validation data, and 10% test data
4. performing image augmentation on the training images only
5. merging the augmented images into the training image folder
6. using an image data generator to automatically generate new image variations for each training, validation, and test folder.

---
### Model Approach & Architecture
This project uses the `EfficientNetB0` model architecture because it is the lightest EfficientNet model for accurately classifying marine animal images blended with blue seawater. In addition, this model only requires low computation.

---
### Evaluation Results
Before Tuning

| Epoch   | accuracy(Train) | loss (Train) | val_accuracy     | val_loss |
| ------- | --------------- | ------------ | ---------------- | -------- |
| Epoch 3 | 0.7816 (78.16%) | 0.7145       | 0.85485 (85.49%) | 0.5167   |

After Fine-Tuning

| Epoch   | accuracy(Train) | loss (Train) | val_accuracy     | val_loss |
| ------- | --------------- | ------------ | ---------------- | -------- |
| Epoch 5 | 0.8195 (81.95%) | 0.5860       | 0.86360 (86.36%) | 0.5334   |

Overall Training, Validation, and Test Evaluation Results

| Train   | 87.09%          |
| ------- | ---------------- |
| Val     | 86.36%          |
| Test    | 85.50%          |

---
### How to Run
Quick installation step:

`pip install -r requirements.txt`

---
Versi Indonesia
---

Keanekaragaman binatang laut dibawah air menghadirkan kekaguman tersendiri. Proyek ini dibuat untuk mengenalkan mesin dengan binatang laut yang berada didalam air. Projek ini dapat digunakan untuk menginisialisasi jenis nama binatang air yang diberikan.

---
### Data Set & Tahap Persiapan Data
**Data Set** yang digunakan berasal dari website Kaggle https://www.kaggle.com/datasets/vencerlanz09/sea-animals-image-dataste .

Dataset pada projek ini menggunakan dataset gambar dengan total 13711 gambar dan 23 kelas. Berikut rincian kelas pada dataset:
| Kategori             | Jumlah Gambar |
|----------------------|-------------- |
| Clams                | 497  	       |
| Corals               | 500           |
| Crabs                | 499           |
| Dolphin              | 782           |
| Eel                  | 497           |
| Fish                 | 494           |
| Jelly Fish           | 845           |
| Lobster              | 499           |
| Nudibranchs          | 500           |
| Octopus              | 562           |
| Otter                | 500           |
| Penguin              | 482           |
| Puffers              | 531           |
| Sea Rays             | 517           |
| Sea Urchins          | 579           |
| Seahorse             | 478           |
| Seal                 | 414           |
| Sharks               | 590           |
| Shrimp               | 488           |
| Squid                | 483           |
| Starfish             | 499           |
| Turtle_Tortoise      | 1903          |
| Whale                | 572           |

dengan total unique shapes sebanyak 73 variasi dengan kanal warna RGB *(Red, Green, Blue)*

**Tahap Persiapan Data** dilakukan untuk menyiapkan data gambar bisa di proses menggunakan model yang sesuai. Berikut tahapan persiapan data yang dilakukan:
1. mengunduh file gambar dari website
2. mengubah nama file sesuai dengan folder disertai dengan urutan gambar
3. membagi data menjadi gambar latih, validasi dan uji dengan porsi 80% gambar latih, 10% data validasi dan 10% data uji
4. melakukan augmentasi gambar pada gambar latih saja
5. menggabungkan gambar hasil augmentasi ke dalam folder gambar latih
6. melakukan image data generator untuk menghasilkan variasi gambar baru secara otomatis untuk setiap folder latih, validasi dan uji.
---
### Pendekatan & Arsitektur Model
Projek ini menggunakan arsitektur model `EfficientNetB0` karena model ini merupakan model EfficientNet yang paling ringan untuk mengakurasi gambar binatang laut yang bercampur dengan warna air laut yang biru. Selain itu model ini hanya membuthkan komputasi yang rendah.  

---
### Hasil Evaluasi
Sebelum Tuning

| Epoch   | accuracy(Train) | loss (Train) | val_accuracy     | val_loss |
| ------- | --------------- | ------------ | ---------------- | -------- |
| Epoch 3 | 0.7816 (78,16%) | 0.7145       | 0.85485 (85,49%) | 0.5167   |

Setelah Fine-Tuning

| Epoch   | accuracy(Train) | loss (Train) | val_accuracy     | val_loss |
| ------- | --------------- | ------------ | ---------------- | -------- |
| Epoch 5 | 0.8195 (81.95%) | 0.5860       | 0.86360 (86,36%) | 0.5334   |

Hasil Evaluasi Latih, Validasi dan Uji secara keseluruhan

| Train   | 87.09%          |
| ------- |---------------- |
| Val     | 86.36%          |
| Test    | 85.50%          |
---
### Cara Menjalankan
Langkah singkat instalasi:

`pip install -r requirements.txt`
