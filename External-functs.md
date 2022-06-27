## External functs.:

* [memset](http://all-ht.ru/inf/prog/c/func/memset.html) - заполняет массив, указанными символами, - void *memset (void *array, int c, size_t n);
* [printf](http://all-ht.ru/inf/prog/c/func/printf.html)
* [malloc](http://www.c-cpp.ru/content/malloc#:~:text=void%20*malloc(size_t%20size)&text=%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5%3A,malloc()%20%D0%B2%D0%BE%D0%B7%D0%B2%D1%80%D0%B0%D1%89%D0%B0%D0%B5%D1%82%20%D0%BD%D1%83%D0%BB%D0%B5%D0%B2%D0%BE%D0%B9%20%D1%83%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C.) - void *malloc(size_t size)
* [free](http://www.c-cpp.ru/content/free) - void free(void *ptr)
* [write](http://www.c-cpp.ru/content/write-rtlwrite#:~:text=%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5%3A,%D0%BF%D1%80%D0%B8%D1%80%D0%B0%D1%89%D0%B5%D0%BD%D0%B8%D0%B5%20%D0%BD%D0%B0%20%D0%BA%D0%BE%D0%BB%D0%B8%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%BE%20%D0%B7%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%BD%D1%8B%D1%85%20%D0%B1%D0%B0%D0%B9%D1%82.) - записывает байты count из буфера buffer в файл, связанный с handle - int write(int handle, void *buf, int count)
* [usleep](http://all-ht.ru/inf/prog/c/func/usleep.html) - приостановка работы потока - int usleep (useconds_t usec)
* [gettimeofday](https://www.opennet.ru/man.shtml?topic=gettimeofday&category=2&russian=0) - определяет / устанавливает время - int gettimeofday(struct timeval *tv, struct timezone *tz); [еще одна полезная ссылка](https://it.wikireading.ru/34323?ysclid=l4wrdmh957157200415)
* [pthread_create](https://www.opennet.ru/man.shtml?topic=pthread_create&category=3&russian=4) - int pthread_create(pthread_t *restrict thread, const pthread_attr_t *restrict attr, void *(*start_routine)(void*), void *restrict arg);
* [pthread_detach](https://www.opennet.ru/man.shtml?topic=pthread_detach&category=3&russian=2) - изменяет состояние потока, превращая его из присоединяемого в отсоединенный (что-то типа процесса-демона: когда он завершается, все занимаемые им ресурсы освобождаются и мы не можем отслеживать его завершение) - int pthread_detach(pthread_t thread)
* [pthread_join](https://www.opennet.ru/docs/RUS/ipcbook/node48.html) - ожидание завершения потока - int pthread_join(thread_t tid, void **status)
* [pthread_mutex_init](http://opennet.ru/cgi-bin/opennet/man.cgi?topic=pthread_mutex_init) - инициализации мьютекса - int pthread_mutex_init(pthread_mutex_t *restrict mutex, const pthread_mutexattr_t *restrict attr)
* [pthread_mutex_destroy](https://www.opennet.ru/man.shtml?topic=pthread_mutex_destroy&category=3&russian=1) - int pthread_mutex_destroy(pthread_mutex_t *mutex)
* [pthread_mutex_lock](https://www.opennet.ru/man.shtml?topic=pthread_mutex_lock&category=3&russian=1) - int pthread_mutex_lock (pthread_mutex_t *mutex)
* [pthread_mutex_unlock](http://opennet.ru/cgi-bin/opennet/man.cgi?topic=pthread_mutex_unlock) - int pthread_mutex_unlock (pthread_mutex_t *mutex)
