## Video

Solo para usuarios de Windows.

<p align="center">
    <a href="http://www.youtube.com/watch?v=O8YXuHNdIIk" target="_tab"/>
    <img src="http://img.youtube.com/vi/O8YXuHNdIIk/0.jpg" 
        title="Setup de entorno (Solo Windows)" 
        alt="Setup de entorno (Solo Windows)"/>
    </a>
</p>

## Steps

**Step 1**: Clonar repo.

```bash
$ git clone https://github.com/adrianmarino/rec-sys.git
$ cd rec-sys
```

**Step 2**: Crear environment.

```bash
$ conda env create -f environment.yml
```

**Step 3**: Activar environment.

```bash
$ conda activate rec-sys
```

**Step 4**: Crear base de datos.

```bash
$ mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS recsys"
$ python manage.py migrate
```

**Step 5**: Cear usuario administrador.

```bash
$ python manage.py createsuperuser
```

**Step 6**: Iniciar aplicación web utilizando una clave secreta dummy.

```bash
$ cd recsys
$ export SECRET_KEY="^BJ>Nzq>*8[HKH/ew:]TdfgD<nul;v9R571yvxI"
$ python manage.py runserver localhost:8000
```

**Step 7**: Ir a http://localhost:8000.

**Step 8**: Levantar jupiter lab.

```bash
$ cd ../
$ jupyter lab

Jupyter Notebook 6.1.4 is running at:
http://localhost:8888/?token=45efe99607fa6......
```

**Step 9**: Ejecutar notebook [data-loader](https://github.com/magistery-tps/rec-sys/blob/main/notebooks/amazon/data-loader.ipynb): Carga de datos en la base de datos de [RecSys](http://recsys.sytes.net:8000) Abstraccion `Repository`.



