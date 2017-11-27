## 1. Introdução
O empacotamento do framework average foi feito seguindo os tutoriais fornecidos pelas comunidades do [Django](https://docs.djangoproject.com/en/1.11/intro/reusable-apps/#packaging-your-app) e da comunidade python [PyPi](https://packaging.python.org/tutorials/distributing-packages/#uploading-your-project-to-pypi), atravez do *The Python Package Index ([PyPi](https://packaging.python.org/))* foi possível realizar distribuição do framework através do instalador pip utilizado amplamente pelos desenvolvedores python.

## 2. Ferramentas usada par o empacotamento
* python - Utilizado para empacotar o projeto em tar.gz, comando utilizado:

``` shell
python setup.py sdist
```

* Twine - Utilizado para subir o empacotamento para a comunidade [PyPi](https://packaging.python.org/) 


## 3. Configurações utilizadas
* Configuração utilizada no setup.py 

![setup.py](images/setup.png)

* Configuração utilizada no MANIFEST.in

![MANIFEST.in](images/manifest.png)
