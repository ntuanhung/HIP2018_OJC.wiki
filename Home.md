Welcome to the HIP2018_OJC wiki!

This project aims to avail our study on Old Japanese Character recognition which is published in HIP2017 and awarded as the best paper. We provide more details on the database (in English) as well as our networks.

# Introduction

# Links
- Center for Open Data in the Humanities [(CODH)](http://codh.rois.ac.jp/)
- PMJT database [http://codh.rois.ac.jp/pmjt/](http://codh.rois.ac.jp/pmjt/)
- PMJT all books (unlabeled) [http://codh.rois.ac.jp/pmjt/book/](http://codh.rois.ac.jp/pmjt/book/)
- PMJT Character dataset introduction [http://codh.rois.ac.jp/char-shape/](http://codh.rois.ac.jp/char-shape/)
- List of books (labeled) [http://codh.rois.ac.jp/char-shape/book/](http://codh.rois.ac.jp/char-shape/book/)
- List of categories [http://codh.rois.ac.jp/char-shape/unicode/](http://codh.rois.ac.jp/char-shape/unicode/)
- Search tool [https://kotenseki.nijl.ac.jp/?ln=ja](https://kotenseki.nijl.ac.jp/?ln=ja)

# Contents
1. Dataset introduction
2. Old Japanese Books
3. Old Japanese Categories
4. HIP OJC paper
   - Network structures
   - Results
   - Discussions

# List of books
## English version
The dataset of Pre-Modern Japanese Characters

If you click on the Kokugaku Bibliography ID (including other ID) or the title, you will be taken to the detailed site for the dataset of Pre-Modern Japanese Characters (Japanese). In addition, the data released or updated in June 2017 is made easier to distinguish, with the Kokugaku bibliography ID being bold.

The ID column is National Institute of Japanese Literature ID.

[List of categories in Pre-Modern Japanese Characters Dataset](http://codh.rois.ac.jp/char-shape/unicode/)

No. | ID | Name | No. of categories | No. of characters | Upload/Update time
----|----|------|-------------------|-------------------|-------------------
1 | 200003076 | 好色一代男 | 1,720 | 63,959 | 2017.06
2 | 200003967 | おらが春 | 1,119 | 11,197 | 2017.06
3 | 200014740 | 雨月物語 | 1,969 | 44,832 | 2017.06
4 | 200021637 | 当世料理 | 417 | 4,871 | 2016.11/2017.06
5 | 200021660 | 養蚕秘録 | 1,758 | 32,525 | 2017.06
6 | 200021712 | 万宝料理秘密箱 | 843 | 24,480 | 2016.11
7 | 200021763 | 膳部料理抄 | 704 | 11,397 | 2016.11
8 | 200021802 | 料理物語 | 560 | 19,575 | 2016.11
9 | 200021851 | かてもの | 430 | 5,599 | 2017.06
10 | 200021853 | 日用惣菜俎不時珍客即席庖丁 | 595 | 9,046 | 2016.11
11 | 200021869 | 料理方心得之事 | 330 | 3,003 | 2016.11
12 | 200021925 | 新編異国料理 | 693 | 4,259 | 2016.11
13 | 200022050 | 料理秘伝抄 | 255 | 9,545 | 2016.11
14 | brsk00000 | 物類称呼 | 2,197 | 75,462 | 2017.06
15 | hnsd00000 | 比翼連理花迺志満台 | 1,972 | 83,492 | 2017.06

# 書名一覧
## 日本語版
日本古典籍字形データセット

日本古典籍字形データセットの書名一覧です。国文研書誌ID（その他のID含む）または書名をクリックすると、日本古典籍字形データセットの詳細ページに移動します。また2017年6月に公開または更新したデータは、国文研書誌IDの背景を黄色として、見分けやすくしています。

[日本古典籍字形データセットの文字種一覧](http://codh.rois.ac.jp/char-shape/unicode/)

並び | 国文研書誌ID | 書名 | 文字種 | 文字数 | 公開時期
-----|-------------|------|-------|--------|--------
1 | 200003076 | 好色一代男 | 1,720 | 63,959 | H29.06
2 | 200003967 | おらが春 | 1,119 | 11,197 | H29.06
3 | 200014740 | 雨月物語 | 1,969 | 44,832 | H29.06
4 | 200021637 | 当世料理 | 417 | 4,871 | H28.11/H29.06更新
5 | 200021660 | 養蚕秘録 | 1,758 | 32,525 | H29.06
6 | 200021712 | 万宝料理秘密箱 | 843 | 24,480 | H28.11
7 | 200021763 | 膳部料理抄 | 704 | 11,397 | H28.11
8 | 200021802 | 料理物語 | 560 | 19,575 | H28.11
9 | 200021851 | かてもの | 430 | 5,599 | H29.06
10 | 200021853 | 日用惣菜俎不時珍客即席庖丁 | 595 | 9,046 | H28.11
11 | 200021869 | 料理方心得之事 | 330 | 3,003 | H28.11
12 | 200021925 | 新編異国料理 | 693 | 4,259 | H28.11
13 | 200022050 | 料理秘伝抄 | 255 | 9,545 | H28.11
14 | brsk00000 | 物類称呼 | 2,197 | 75,462 | H29.06
15 | hnsd00000 | 比翼連理花迺志満台 | 1,972 | 83,492 | H29.06

# Old Japanese Character Recognition based on Machine Learning
## English version

This data set is intended to be used as a data set for character recognition by machine learning. For character shapes included in the data set, please see the list of character types.

In addition, we prepared a character recognition sample program (Python) using deep learning so that we can try character recognition by machine learning. Since the sample program uses the deep learning library Keras, we need an environment that Keras can run.

[Sample code (TAR + GZ 24.57 MB)](http://codh.rois.ac.jp/char-shape/software/pmjt_sample_20161116.tar.gz)

This is a simple program that uses MNIST's character recognition program (CNN) as it is and classifies 10 frequently occurring characters in the data set. It is the one that becomes "baseline" to the last, although it does not result in high performance as it is, please use it with various improvements.

In addition, please publish research results, data, software etc. obtained using this data set to the open. I would like to bring together everyone's wisdom towards the solution of the Grand Challenge 'Scriptome Analysis' of deciphering all the Japanese classics.

# 機械学習による文字認識
## 日本語版
このデータセットは、機械学習による文字認識のためのデータセットとして利用することを目的としています。データセットに含まれる文字の字形については文字種一覧をご覧下さい。

また、機械学習による文字認識をお試しできるよう、ディープラーニング（deep learning）を用いた文字認識のサンプルプログラム（Python）を用意しました。サンプルプログラムは深層学習ライブラリKerasを用いておりますので、Kerasが実行できる環境が必要です。

[サンプルコード（TAR+GZ 24.57 MB）](http://codh.rois.ac.jp/char-shape/software/pmjt_sample_20161116.tar.gz)

これはMNISTの文字認識プログラム（CNN）をそのまま用いて、データセット内で出現頻度の高い10文字を分類するという単純なプログラムです。あくまで「ベースライン」となるものであり、このままで高い性能が出るわけではありませんが、色々と改良してお使いください。

また、このデータセットを用いて得られた研究成果やデータ、ソフトウェアなどは、ぜひオープンに公開してください。日本の古典籍を全解読するというグランドチャレンジ「スクリプトーム解析」の解決に向けて、みなさまの知恵を結集していきたいと考えています。