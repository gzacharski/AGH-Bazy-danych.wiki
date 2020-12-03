1. Należy pobrać program [Postman](https://www.postman.com/downloads)
1. W programie można wykonywać następujące [zapytania](https://github.com/gzacharski/AGH-Bazy-danych/wiki/W%C4%99z%C5%82y).
1. Można tez wykorzystać przygotowany [skrypt](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/postman/Bazy%20danych%20Neo4j.postman_collection.json)
1. By z niego skorzystać, należy go najpierw zaimportować do programu Postman. Należy wybrać File -> Import -> Upload file -> Wybrać z dysku pobrany plik
1. Należy zaimportować też [zmienne środowiskowe](https://github.com/gzacharski/AGH-Bazy-danych/blob/main/postman/Bazy%20danych.postman_environment.json) oraz zmienić zakładkę z "No environment" -> "Bazy danych"
1. Następnym krokiem jest otworzenie Collection Runnera. W tym celu trzeba kliknąć File -> New Runner Window.
1. W nowo otworzonym oknie wybieramy Bazy danych Neo4j z dostępnych kolekcji, sprawdzamy pole environement czy jest ustawione na Bazy danych i klikamy RUN.
1. Program przeprowadza zautomatyzowane testy manualne oraz raportuje otrzymane wyniki.
