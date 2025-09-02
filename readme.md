- Criar uma pasta de trabalho
- Abrir essa pasta no VSCode
- Criar o ambiente virtual
    - python -m venv <nomedoambiente>
- Abrir o terminal
- Ativar o ambiente virtual(nomedoambiente)    
    - nomedoambiente/Scripts/activate (se funcionar fica verdinho)
- Instalar a bioblioteca DJANGO
- pip install django
- Criar o projeto
    - django-admin startproject <nomedoprojeto> .
- Rodar o projeto
    - manage.py runserver
    [127.0.0.1:8000](http://127.0.0.1:8000/) (abrir o navegador)
- Ajustar as configurações do projeto (settings.py)
    - Ajustar a linguagem
    - Adicionar o diretório de template
    - Configurar as variaveis globais de STATIC e MEDIA
    - Instalar o (os) apps que forem criados
- Dentro da pasta de Projeto
    - Criar a pasta templates
        - Criar um arquivo base.html
    - Criar a pata static
        - Criar as pastas:
            - img
                - favicon.png
            - css
                - main.css
            - js            
- Criar um App
    Certifique-se de estar dentro da pasta de projeto (cd nomedapasta)
    - manage.py startapp <nomedoapp> ou django-admin startapp <nomedoapp>
-  Instalar o recem instalado app ao projeto
    - INSTALLED_APPS [
        ...
         '<nomedoprojeto>.<nomedoapp>.apps.<Nomedoapp>Config'
    ]
- No arquivos apps.py do app, adicionar no name
    name = '<nomedoprojeto>.<nomedoapp>'
- Na pasta do app
    - Criar uma pasta de templates
        - Criar um arquivo index.html
            - Usar o base.html como modelo
    - Views.py
        - Adicionar uma requisição para carregar a página index
    - Criar um arquivo chamado urls.py
        - Adicionar as rotas exclusivas do app
- No urls.py do projeto, fazer o include do urls.py do app
- Para manipular o banco de dados
    - Execute o comando manage.py makemigrations para coletar todas as migrações não criadas
    - Execute o comando manage.py migrate para aplicar as migrações para o banco
- SuperUsuário
    - Execute o comando manage.py createsuperuser para criar o usuário com permissões administrativas
- Rode a aplicação e verifica a rota http://127.0.0.1:8000/admin
    python - manage.py runserver



