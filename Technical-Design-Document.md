# Technical Design Document
# Incremental Game

***

## Content Version History
* 04-10-2021 | v0.0 | Rahmat Alrafi Trikada | Initial Wiki

***

# Introduction
Incremental Game merupakan sebuah casual game yang dimana pemain bisa mentap icon coin untuk mendapat coin ataupun menunggu saja untuk mendapatkan coin yang bisa digunakan untuk mengupgrade level. Game ini bisa menyimpan data lewat cloud ataupun secara lokal pada device pemain.

## Purpose & Objective
Incremental Game menargetkan pemain casual, terutama penggemar game idle/clicker/incremental agar dapat dimainkan ketika sela-sela aktifitas pemain.
Target utama dalam game ini adalah untuk menaikkan level dan meng-unlock resource baru supaya coin yang dikumpulkan semakin banyak.

## Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Dalam 1 detik, pemain akan mendapatkan sejumlah n coin sesuai dengan level dan resource apa saja yang sudah di-unlock.
* Pemain dapat mengumpulkan coin dengan tap gambar coin
* Pemain dapat men-unlock resource yang terkunci.
* Pemain dapat level-up resource yang sudah terbuka
* Masing-masing resource mempunyai batas coin yang harus terkumpulkan untuk men-unlock resource tersebut.
* Data coin yang di peroleh pemain dapat disimpan di penyimpanan lokal ataupun cloud.
* Resource yang sudah di unlock dan level resource tersebut dapat disimpan di penyimpanan lokal ataupun cloud.


***

# Technical Overview

## Target System Requirements

Platform/OS: Min. Android 4.1 API Level 16
RAM:512 MB

## Tools Used

Users    |      Tool      |    Use    
Program       Java SDK      jdk_v1.8.0 and jre_v1.8.0 or later
Program     Android SDK     API Level 16 or later 
Program        Unity        Ver 2018.3.3f1
Program     Firebase SDK    Ver 8.3.0

## Engines & Middleware

Game ini akan dibuat dengan menggunakan Unity2D game engine. Game membutuhkan android sdk supaya bisa diubah menjadi aplikasi android. Untuk mengupload data pemain ke cloud, firebase sdk akan digunakan sebagai alat untuk mengupload data ke server firebase.

## File Format
* .png
* .cs

## Technical Code

* Platform: Android Mobile
* Programming Language: C#

# Technical Feature

## Men-tap gambar coin untuk mendapatkan coin

Gambar coin dapat di-tap oleh pemain dan menghasilkan coin yang nantinya bisa digunakan untuk unlock dan level-up resource.

### Implementation 1 - Different script for controlling tap mechanism

Area disekitar gambar coin akan diberikan sebuah game object image dengan alpha = 1, dan game object tersebut memiliki script yang akan menghandle interaksi tap yaitu TapArea, dan mekanisme mendapatkan coin diatur dalam sebuah script GameManager yang akan dipanggil oleh script 

### Selected Implementation

Dengan memisahkan mekanisme mendapatkan coin dan mekanisme tap, maka kode program tidak akan sulit untuk di refactor dan diperbaiki jika ada bug yang terjadi. Maka membuat script yang berbeda untuk mengatur coin yang didapat dan mekanisme tap adalah solusi yang dipilih.

## Mendapatkan coin secara otomatis

Coin  secara otomatis akan diperoleh oleh pemain setiap 1 detik sekali, dan jumlah coin yang didapatkan dipengaruhi oleh seberapa banyak resource yang di unlock dan seberapa besar level resource tersebut.

### Implementation 1 - Use GameManager script 

GameManager akan mengatur seberapa banyak coin yang didapatkan dalam 1 detik dan berapa persen coin yang didapat dari total coin dari resource yang sudah di unlock.

### Selected Implementation

Mekanisme mendapatkan coin secara otomatis dikendalikan oleh satu script saja, yaitu oleh script GameManager.

## Meng-unlock resource dan level-up resource

Resource dalam game ini sangat penting karena jika pemain ingin mendapatkan lebih banyak coin, maka resource yang dimiliki haruslah banyak juga. Untuk unlock resource dan juga level-up resource haruslah memiliki batas coin yang harus terpenuhi.

### Implementation 1 - Create 1 script to control resource  

Membuat sebuah script bernama ResourceController untuk mengatur nama, level, hingga syarat meng-unlock juga level-up resource tersebut, yang nantinya semua resource tadi akan disimpan dalam GameManager. Untuk menyimpan data suatu resource, dibuatkan sebuah struct yang menyimpan data untuk resource.

### Selected Implementation

Solusi yang dipilih adalah membuat 1 script yang akan mengatur bagaimana unlock dan upgrade resource dan mengambil data coin dari game manager yang akan dibandingkan dengan coin yang dibutuhkan oleh resource.

## Save and Load Locally and From Cloud

Data pemain dapat disimpan dalam device pemain dan diload juga dari device pemain. Pemain juga dapat menyimpan datanya lewat cloud dan load data kembali lewat cloud. Proses penyimpanan data lewat cloud harus dilakukan secara otomatis dengan menggunakan Firebase untuk menyimpan dan me-load data.

### Implementation 1 - Create script that handles user data and create script that manage user data.  

Membuat script yang menyimpan data pemain dan membuat script mengatur data pemain, juga membuat script yang akan menyimpan achievement pemain. Script-script ini akan dibuat dalam bentuk static yang nanti akan diakses oleh script resource controller dan game manager. Lalu akan dibuatkan scene khusus yang bisa digunakan pemain untuk me-load secara local atau cloud.

### Selected Implementation

Script yang berbeda untuk menyimpan data dan mengatur data, dan membuat mereka dapat diakses oleh semua script.

# Technical Design

## Class Diagram

![Class Diagram Image](https://drive.google.com/file/d/1TJlFPTjWL-TpU0Ms0QScmR0HaIiAYcld/view?usp=sharing)

## Activity Diagram

![Activity Diagram](https://drive.google.com/file/d/1zkaiCIURiZotM71djFbWLDGzdM2OjYQf/view?usp=sharing)
