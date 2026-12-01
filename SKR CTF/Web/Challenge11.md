# SQL THAT YOU CAN’T SEE

In this challenge , I  try  test email parameter with put single quote , it shows error , when add # it shows response. Then I see instruction of this challenge , it shows the email address is godam@kuki.com and password contain only 11 lowercase character.  I tried all blind sql tactic like error based and time based but still nothing change. 

Then go back to challenge , I click second hint , it shows  godam@kuki.com' and password like 'k%'# . Then , I copy it and paste in email parameter and password random , it shows successfully login as admin. 

<img width="864" height="406" alt="image" src="https://github.com/user-attachments/assets/a0956180-489a-4caa-ab34-1e3685ab6f18" />

When I replace with godam@kuki.com' and password like 'q%'#  it show wrong email and password. Then it confirm can do boolean sql injection. K is first letter of password. 

<img width="865" height="425" alt="image" src="https://github.com/user-attachments/assets/3773949f-963b-4dd5-9320-27807de19c31" />

When , I add character ‘u’  which will be ku , it got response 1712 if put other character , then content length : 1655 . Then continuously add the correct character one by one manually until get the password (11 letters)

<img width="865" height="426" alt="image" src="https://github.com/user-attachments/assets/4b835645-21a1-4fe2-b31d-014c2178f4c7" />

Finally , successfully I found out the password . The password is kukilovessql . The flag should be: SKR{kkukilovessql}

<img width="864" height="368" alt="image" src="https://github.com/user-attachments/assets/06472540-bc87-4754-8b89-531627969c3b" />



