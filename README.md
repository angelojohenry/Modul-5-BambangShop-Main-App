# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Subscriber model struct.`
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Subscriber repository.`
    -   [ ] Commit: `Implement list_all function in Subscriber repository.`
    -   [ ] Commit: `Implement delete function in Subscriber repository.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [ ] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [ ] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [ ] Commit: `Implement publish function in Program service and Program controller.`
    -   [ ] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1
1. Subscriber hanya berfungsi sebagai model data yang menyimpan informasi seperti url dan name. Semua subscriber diproses dengan cara yang sama, yaitu menerima notifikasi melalui url yang dimiliki.

Oleh karena itu, penggunaan trait tidak diperlukan dalam implementasi. Struct sudah cukup untuk merepresentasikan subscriber.

2. Penggunaan Vec tidak cukup untuk memenuhi kebutuhan sistem. Struktur data berbasis map seperti DashMap lebih tepat digunakan karena mendukung keunikan data dan lebih efisien.

3. Penggunaan Dashmap tetap diperlukan setelah menerapkan singleton pattern untuk memastikan thread safety.
#### Reflection Publisher-2
1. Dengan memisahkan service dan repository dari model maka:
-Kode lebih modular karena setiap bagian memiliki tanggung jawab yang jelas
-Lebih mudah dimaintain
-Lebih mudah ditest
-Scalability lebih baik

2. Jika kita hanya menggunakan model, maka model akan menjadi terlalu kompleks (God Object).
Beberapa dampaknya, yaitu:
-Program model harus mengatur produk sekaligus subscriber
-Subscriber model harus menangani penyimpanan, pencarian, dan notifikasi
-Notification model harus tahu cara mengirim notifikasi dan mengakses subscriber
Akibatnya yaitu tight coupling antar model, kode menjadi sulit dibaca, serta sulit untuk ditest.

3. Postman membantu pengerjaan dengan:
-Mengirim HTTP request dengan mudah
-Menguji endpoint
-Melihat response dari server secara langsung
#### Reflection Publisher-3
1. Di tutorial ini, variasi observer pattern yang digunakan yaitu push model.
Pada Push Model, publisher secara aktif mengirimkan seluruh data yang dibutuhkan ke subscriber. Hal ini terlihat pada fungsi notify, di mana publisher membuat objek Notification yang berisi:
-product_title
-product_type
-product_url
-subscriber_name
-status

2. Kelebihan dari pull model:
-Subscriber dapat mengambil data sesuai kebutuhan
-Publisher tidak perlu mengirim semua data
-Publisher tidak perlu tahu detail kebutuhan subscriber
Kekurangan dari pull model:
-Lebih kompleks, karena subscriber harus melakukan request tambahan
-Membutuhkan extra network call
-Menambah beban sistem karena perlu mengirim banyak request ke publisher

3. Dampak tidak menggunakan multi-threading adalah:
-Performa menurun dan proses akan lama jika ada banyak subscriber
-Response API lebih lambat
-User experience buruk karena delay meningkat