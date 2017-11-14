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
W tym pliku dodam definicje funkcji `is_proc_ready(rp)` oraz zmodyfikuje wywołania:
* pick_proc 
* ready 
* unready 
* sched 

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

### /usr/src/kernel/main.c
Proces INIT nie powstaje przez FORK - musimy 
<pre>
proc[NR_TASKS+INIT_PROC_NR].indexInQueue = 1; /* Init się nie forkuje - manualnie ustawiamy mu index w kolejce na 1 */
proc[NR_TASKS+INIT_PROC_NR].queueNum = 1; /* Init się nie forkuje - manualnie ustawiamy mu numer kolejki na 1 */
</pre>
W obsłudze wywołania `FORK` dodam domyślną wartość 
<pre>
rpc->queueNum = 1; 
</pre>
Procesy dodaja sie na koniec kolejki
w ready sa dpinane do kolejki nie ma w nich znacznika ktore sa w kolcje!!!

### /usr/include/minix/com.h
W tym pliku dodajemy numery wowołań, które będzie obsługiwało samo jądro.
<pre>
# define SYS_GETLOT 22 /* fcn code for sys_getlot(proc) */
# define SYS_SETLOT 23 /* fcn code for sys_setlot(proc, newlot) */
</pre>

### /usr/src/kernel/system.c
W tym pliku dodamy prototypy właściwych już wywołań realizowanych przez jądro. Będą to `getqueueNum` i `setqueueNum`. Pomocnikiem będzie funkcja wyszukująca proces w tablicy na podstawie pidu i zwracająca wskazanie na niego.
<pre>
 _PROTOTYPE( struct proc * find_user_proc_by_pid, (pid_t) );
 FORWARD _PROTOTYPE( int do_getqueueNum, (message *m_ptr) );
 FORWARD _PROTOTYPE( int do_setqueueNum, (message *m_ptr) );
 </pre>
 oraz
<pre>
case SYS_GETQUEUENUM: r = do_getqueueNum(&m); break;
case SYS_SETQUEUENUM: r = do_setqueueNum(&m); break;
</pre>

W tym pliku zaimlementuje obsługę wywołań `do_getqueueNum` i `do_setqueueNum`

### /usr/include/minix/callnr.h
Definiowanie wywołania dostępnych z poziomu użytkownika poprzez moduły.
Stałą `NCALLS ` zwiekszamy o 2.
Na dole dodajemy nasze wywołania. 
<pre>
#define GETQUEUENUM 78
#define SETQUEUENUM 79
</pre>
### /usr/src/fs/table.c
Musimy uzupełnić tabelę modułu FS o dwa wywołania. Nie są one jednak implementowane w tym module, więc zamiast nazw funkcji podajemy puste odwołania – no_sys.
<pre>
no_sys, /* 78 = unused */
no_sys, /* 79 = unued */
</pre>
### /usr/src/mm/table.c
Funkcje obsługiwane przez moduł MM - dodajemy rozwiązania ich nazw.
<pre>
do_getlot, /* 78 = getqueueNum */
do_setlot, /* 79 = setqueueNum */
</pre>
### /usr/src/mm/proto.h
W sekcji main.c dodajemy prototypy:
<pre>
_PROTOTYPE( int do_getqueueNum, (void) );
_PROTOTYPE( int do_setqueueNum, (void) );
</pre>
### /usr/src/mm/main.c
<pre>
/*
Funkcja do_getqueueNum musi być wywołana bezpośrednio przez jądro
@kernel/system.c
*/
PUBLIC int do_getqueueNum()
{
        message m = mm_in;
        return _taskcall(SYSTASK, SYS_GETQUEUENUM, &m);
}
/*
Funkcja do_setqueueNum musi być wywołana bezpośrednio przez jądro
@kernel/system.c
*/
PUBLIC int do_setqueueNum()
{
        message m = mm_in;
        return _taskcall(SYSTASK, SYS_SETQUEUENUM, &m);
}
</pre>

### /usr/include/roundRobin.h
Użytkownik bedzie mogl używać funkcji `getqueueNum` oraz `setqueueNum` dzięki dołączeniu za pomocą `#include`

Zawartosc `roundRobin.h`
<pre>
int getqueueNum(pid_t pid);
int setqueueNum(pid_t pid, unsigned short new_lot);
</pre>
# Implementacja testowania

### /usr/src/tmp/test.sh
Skrypt uruchamiający równocześnie kilka programów test które zostana umieszczone w kolejkach od 1 do 3. Skrypt mierzy czas do zakonczenia tych procesów.

### /usr/src/tmp/test.c
Cele programu test:
* nadać priorytet zadany przez parametr uruchomieniowy
* wykonywac operacje
* zakonczyc sie




