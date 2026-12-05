# temperature exchange
my first bithub repository 

#temperature converter

unit= input("is the temparture in celcius or ferinhite (C/F) :")
temp= float(input("enter the tempature :"))

if unit =="C" or unit == "c":
	print(f"the tempatuer in farinhate is {(temp*9/5)+32}")

elif unit =="F" or unit=="f":
	print(f"the tempature in celius is {(temp-32)*5/9} ")
	
else: print(" invalid input")