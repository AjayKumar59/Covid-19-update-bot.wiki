Welcome to the Covid-19-update-bot wiki!
## How To Create Covid-19 Update Bot project with python programming language in Virtual studio
Create Covid-19 Update Bot project with python programming language in the Virtual studio code

![Covid-19 Update Bot](https://github.com/AjayKumar59/Covid-19-update-bot/blob/master/covid-19.png)

Covid-19 Update Bot project Code With Python 👇👇👇👇

`  import requests
from win10toast import ToastNotifier
import json
import time

def update():

    r = requests.get('https://coronavirus-19-api.herokuapp.com/all')
    data=r.json()
    text = f'Confirmed cases: {data["cases"]} \nDeaths: {data["deaths"]} \nRecovered : {data["recovered"]}'
    while True:
        toast=ToastNotifier()
        toast.show_toast('Covid-19 update', text,duration=20)
        time.sleep(60)

update() `



[Covid-19 Update Bot project](https://github.com/AjayKumar59/Covid-19-update-bot/blob/master/COVID-19.PY)



