# OPIS IMPLEMENTACJI

Należy zaimplementować wywołanie umożliwiające zmiane kolejki procesu oraz odczyt kolejki procesu. 
Nazwy funkcji to: `setqueueNum` oraz `getqueueNum`.
Naszemu systemowi szeregowania podlegają jedynie procesu USER.


## Zmiany w strukturach

### /usr/src/kernel/proc.h
W tym pliku dodajemy do struktury procesu `proc` 
> unsigned char queueNum; /*numer kolejki w której jest*/

> unsigned char num_tickets indexInQueue;  /*jego numer w kolejce*/