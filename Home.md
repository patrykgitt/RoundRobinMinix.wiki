SZEREGOWANIE PROCESÓW WEDŁUG ALGORYTMU ROUND ROBIN Z PRIORYTETYZACJĄ
------------------------------------------------------
Wady:

Zalety:

------------------------------------------------------
# OPIS IMPLEMENTACJI

Należy zaimplementować wywołanie umożliwiające zmiane kolejki procesu oraz odczyt kolejki procesu. 
Nazwy funkcji to: `setqueueNum` oraz `getqueueNum`.
Naszemu systemowi szeregowania podlegają jedynie procesu USER.

### /usr/src/kernel/proc.h
W tym pliku dodajemy do struktury procesu `proc`
<pre>
unsigned char queueNum; /*numer kolejki w której jest*/
unsigned char indexInQueue;  /*jego numer w kolejce*/
</pre>
### /usr/src/kernel/proc.c
Zmienna `totalInFirst` przechowuje liczbe procesow w pierwszej kolecje.
Zmienna `toRunInFirst` przechowuje indekes procesu w kolejce, proces ten zostanie uruchomiony jako nastepny.
Każda z trzech kolejek ma swoje zmienne.
<pre>
unsigned short totalInFirst = 0; /* Na początku nie ma żadnego procesu, więc kolejka jest pusta */ 
unsigned short totalInSecond = 0; /* Na początku nie ma żadnego procesu, więc kolejka jest pusta */ 
unsigned short totalInThird = 0; /* Na początku nie ma żadnego procesu, więc kolejka jest pusta */ 
unsigned short toRunInFirst = 0; /* Na początku nie ma żadnego procesu, więc nie ma procesu wyznaczonego do działania */ 
unsigned short toRunInSecond = 0; /* Na początku nie ma żadnego procesu, więc nie ma procesu wyznaczonego do działania */ 
unsigned short toRunInThird = 0; /* Na początku nie ma żadnego procesu, więc nie ma procesu wyznaczonego do działania */ 
</pre>
### /usr/src/kernel/proto.h
Dodajemy prototyp
`_PROTOTYPE( unsigned short is_proc_ready, (struct proc * rp) );`

Implementacja znajdzie sie w pliku `proc.c`
<pre>
<code>
 PUBLIC unsigned short is_proc_ready(rp)
 struct proc * rp;
 {
	struct proc * xp;
	xp = rdy_head[USER_Q];
	while(xp != NIL_PROC)
	{
	        if(xp == rp)
			return 1;
		xp = xp->p_nextready;	
	}
	return 0;
 }
</pre>
</code>


