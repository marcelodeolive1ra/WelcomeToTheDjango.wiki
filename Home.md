# Programa de Capacitação em Django

## Aula 1 - 18/01/2017

- Criação de um projeto Django no PyCharm
- Explicação do conceito de ambientes virtuais
- Criação de um ambiente virtual no PyCharm
- Explicação da diferença entre Projeto e App
- Explicação da estrutura dos arquivos de um projeto Django (`__init__.py`, `settings.py`, `urls.py` e `wsgi.py`)
- Explicação das configurações do arquivo `settings.py`: `BASE_DIR`, `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `INSTALLED_APPS`, `MIDDLEWARE`, `ROOT_URLCONF`, `TEMPLATES`, `WSGI_APPLICATION`, `DATABASES`, `AUTH_PASSWORD_VALIDATORS`, `LANGUAGE_CODE`, `TIME_ZONE`, Configurações de internacionalização, `STATIC_URL`
- Como rodar o servidor de desenvolvimento:
     - Pelo PyCharm
     - Pelo terminal (`./manage.py runserver`)
     - Disponibilizando o projeto na internet (`./manage.py runserver 0.0.0.0:porta` + modificação da configuração `ALLOWED_HOSTS` no arquivo `settings.py`)
- Criação de um novo app (`./manage.py startapp app_label`)
- “Instalação” do novo app no projeto (inclusão do app na configuração `INSTALLED_APPS` do arquivo `settings.py`)
- Estrutura dos arquivos de um app (`__init__.py`, `models.py`, `tests.py`, `apps.py`, `admin.py`, `views.py`)
- Explicação do conceito de banco de dados orientado a objetos e arquivos de migrações
- Aplicando a migração inicial do banco de dados (`./manage.py migrate`)
- Acessando o app Django Admin
- Criando um superusuário (`./manage.py createsuperuser`)
- Login no Django Admin
- Configuração de URLs do projeto
- Criação e configuração de um novo arquivo de URLs para o app
- Criando uma view
- Criando templates
- Renderizando templates
- Passando contexto para templates
- Tags de templates (variáveis, `if`, `for`)
- Regras de acesso a variáveis do dicionário de contexto (ponto ao invés de indexação, por exemplo)
- “Atalho” `render_to_response` para renderização de templates nas views