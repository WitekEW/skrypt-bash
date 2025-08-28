# skrypt-bash

#!/bin/bash

while [[ True = True ]]; do

echo "Dzien dobry, pole której figury chciałbys obliczyć.Wybierz z menu numer":

echo "1. Kwadrat"
echo "2. Prostokąt"
echo "3. Koło"
echo "q  wyjscie z programu"

read wybor
 
	if [ $wybor = 1 ]; then
		echo "Wybrałeś kwadrat, podaj długość boku a:"
		read a
		pole=$(echo "scale=5; $a * $a" | bc)  # scale zaokraglanie wartosci 
			echo "Pole kwadratu o długosci $a wynosi:", $pole 
 
	elif [ $wybor = 2 ]; then
		echo "Wybrałeś prostokąt, podaj długość boku a:"
		read a
		echo "podaj długość boku b:"
		read b
		pole2=$(echo "scale=5; $a * $b" | bc)
			echo "Pole prostokątu o wymiarach $a x $b wynosi:", $pole2
	elif [ $wybor = 3 ]; then
		echo "Wybrałeś koło podaj promień R:"
		read R
		pi=3.141592653589793
		pole3=$(echo "scale=15; $pi * $R * $R" | bc )  # scale - jeśli chcemy uzywac liczb zmiennoprzecinkowych
			echo "Pole koła o promieniu $R wynosi:", $pole3
	elif [ $wybor = q ]; then 
		exit 0    # kończy program bez pokazania błędu
        else 
		 echo "Błędny wybór spróbuj jeszcze raz"
	fi
done
