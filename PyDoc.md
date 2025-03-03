

Narzędzie PyDoc

Link: https://docs.python.org/3/library/pydoc.html Instalacja

To narzędzie jest dostępne jako moduł do instalacji z managera pakietów pip dołączony do Interpretera przez twórców Python'a

pip install pydoc

python3 -m pip install pydoc

Użycie

Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym:

pydoc -w MojaKlasa
![image](https://github.com/user-attachments/assets/a427ae1a-51d2-448a-a4bb-3ebde959e584)


pydoc -w MojModul/MojaKlasa

Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie:

python3 -m pydoc -w MojaKlasa

python3 -m pydoc -w MojModul/MojaKlasa Wynik
![image](https://github.com/user-attachments/assets/a427ae1a-51d2-448a-a4bb-3ebde959e584)