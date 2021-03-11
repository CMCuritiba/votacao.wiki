## 1. Instalar pacotes necessários
```bash
git
supervisor
nginx
memcached
libpq-dev
python-dev
python3.5-dev
python-pip
python-virtualenv
libfreetype6-dev
libncurses5-dev
libxml2-dev
libxslt1-dev
zlib1g-dev
libffi-dev
libsasl2-dev
libldap2-dev
libssl-dev
libpcap0.8-dev
python3-setuptools
libjpeg62-turbo-dev
curl
libreoffice-core
libreoffice-writer
enchant
```

## 2. Instalar node e bower
```bash
curl -sL https://deb.nodesource.com/setup_8.x | bash -
apt-get install -y nodejs
npm install -g bower
```

## 3. Criar ambiente virtual utilizando o virtualenv 
https://virtualenv.pypa.io/en/latest/user_guide.html

Usar o python 3.4 neste ambiente virtual

## 4. Clonar repositório

## 5. Criar diretório no nginx
```
diretório_html_do_ngix/votacao
diretório_html_do_ngix/votacao/logs
```

## 6. Instalar pacotes python neste ambiente virtual
```bash
pip install -r requirements/production.txt
```

## 7. Instalar pacotes bower
```bash
python manage.py bower_install --settings=config.settings.production
```

## 8. Gerar todos os arquivos html e css
```bash
python manage.py collectstatic --noinput --settings=config.settings.production
```

## 9. Criar links simbólicos para supervisor, nginx e start
https://github.com/CMCuritiba/votacao/blob/master/deploy/staging/supervisor.conf => /etc/supervisor/conf.d/votacao.conf
https://github.com/CMCuritiba/votacao/blob/master/deploy/staging/nginx.conf => /etc/nginx/sites-enabled/votacao
https://github.com/CMCuritiba/votacao/blob/master/deploy/staging/run.sh => dar permissões para executável

## 10. Rodar migrations
```bash
python manage.py makemigrations --settings=config.settings.production
python manage.py makemigrations votacao --settings=config.settings.production
python manage.py migrate --settings=config.settings.production
```

## 11. Atualiza o cron
```bash
python manage.py crontab add --settings=config.settings.production
```

**Sequência e comandos retirados do arquivo de deploy Fabric em** : https://github.com/CMCuritiba/votacao/blob/master/fabfile.py