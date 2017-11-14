SZEREGOWANIE PROCESÓW WEDŁUG ALGORYTMU ROUND ROBIN Z PRIORYTETYZACJĄ
------------------------------------------------------
Wady:
* Tylko trzy stopnie priorytetu
* Słabsza obsługa procesów obliczeniowych, algorytm nie przewiduje tego że taki proces bedzie potrzebowal wiecej czasu procesora do ukończenia.

Zalety:
* Mała złożoność obliczeniowa
* Dobra obsługa procesów interaktywnych
------------------------------------------------------
# OPIS IMPLEMENTACJI

Należy zaimplementować wywołanie umożliwiające zmiane kolejki procesu oraz odczyt kolejki procesu. 
Nazwy funkcji to: `setqueueNum` oraz `getqueueNum`.
Naszemu systemowi szeregowania podlegają jedynie procesu USER.

### /usr/src/kernel/proc.h
W tym pliku dodajemy do struktury procesu `proc`
<pre>
unsigned char queueNum; /*numer kolejki w której jest*/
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
bool goToFirst = 0; /* obsluz trzecia kolejke */
bool goToSecond = 0; /* obsluz trzecia kolejke */
bool goToThird = 0; /* obsluz trzecia kolejke */
</pre>
W tym pliku dodam definicje funkcji `is_proc_ready(rp)` - przyda sie przy wywolaniach `setqueueNum` oraz `getqueueNum`
Zmodyfikuje wywołania:
* `pick_proc `
	+ Przegladamy liste `rdy_head[USER_Q]` w while
	+ Wykonujemy zadania inkrementujac toRunInFirst Jezeli `toRunInFirst == totalInFirst` to nastepnym wywolaniu wykonujemy proces z drugiej kolejki `goToSecond=TRUE` .
	+ Wykonujemy po jednym zadaniu z drugiej kolejki, inkrementujemy `toRunInSecond` i wracamy do pierwszej `goToFirst=TRUE`. Jezeli `toRunInSecond == totalInSecond` to w nastepnym wywolaniu ustawiamy `goToThird=TRUE`
	+ Wykonujemy po jednym zadaniu z trzeciej kolejki, inkrementujemy `toRunInThird` i wracamy do pierwszej `goToFirst=TRUE`. Jezeli `toRunInThird == totalInThird` to w nastepnym wywolaniu ustawiamy `goToFirst=TRUE`
* `ready` 
Dla przykładu:
	+ Inkrementujemy `totalInFirst` 
	+ Dodajemy procesu do listy gotowych procesów. Przy czym w taki sposób aby procesy z kolejki 1 były na początku. Potem procesy z kolejki drugiej a na końcu te z trzeciej.Takie podejście jest bardziej optymalne. Jest tak ponieważ procesy z kolejki pierwszej są wybierane najczęsciej. Dzięki temu, że są na początku listy średni czas jej przeszukiwania zmaleje.
* `unready` 
Dla przykładu:
	+ Dekrementujemy `totalInFirst` 
	+ Usuwamy procesz z listy gotowych procesów. 
	+ Aktualizujemy `toRunInFirst`
* `sched` 
	+ Komentuje sekcje odpowiedzialna za szeregowanie procesów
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
# define SYS_GETQUEUENUM 22 /* fcn code for sys_getqueueNum(proc) */
# define SYS_SETQUEUENUM 23 /* fcn code for sys_setqueueNum(proc, newlot) */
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
no_sys, /* 79 = unused */
</pre>
### /usr/src/mm/table.c
Funkcje obsługiwane przez moduł MM - dodajemy rozwiązania ich nazw.
<pre>
do_getqueueNum, /* 78 = getqueueNum */
do_setqueueNum, /* 79 = setqueueNum */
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
Skrypt uruchamiający równocześnie kilka programów test które zostana umieszczone w kolejkach od 1 do 3. Skrypt zwraca czas do zakonczenia tych procesów.

### /usr/src/tmp/test.c
Cele programu test:
* nadać priorytet zadany przez parametr uruchomieniowy
* wykonywac operacje
* zakonczyc sie

Skrypt uruchamiamy poprzez 
> ./test PRIORYTET