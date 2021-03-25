# Alterar hosts e user caso necessário
```bash
def staging():
	env.hosts = ['staging.cmc.pr.gov.br'] # ALTERAR CASO NECESSÁRIO
	env.environment = 'staging'	
	env.user = 'suporte' # ALTERAR CASO NECESSÁRIO
	env.virtualenv = '/usr/share/envs/{}'.format(ENV_NAME)
	env.activate = 'source /usr/share/envs/{}/bin/activate'.format(ENV_NAME)
	env.wwwdata = 'www-data'
	env.python_location = '/usr/bin/python3.5'

@task
def production():
	env.hosts = ['sucupira.cmc.pr.gov.br'] # ALTERAR CASO NECESSÁRIO
	env.environment = 'production'	
	env.user = 'suporte' # ALTERAR CASO NECESSÁRIO
	env.virtualenv = '/usr/share/envs/{}'.format(ENV_NAME)
	env.activate = 'source /usr/share/envs/{}/bin/activate'.format(ENV_NAME)
	env.wwwdata = 'www-data'
	env.python_location = '/usr/bin/python3.5'
```

# Instalação do Zero (máquinas novas)
Trocar staging por production de acordo com o ambiente.
```bash
fab staging bootstrap
fab staging git_update
fab staging manage_makemigrations
fab staging manage_migrate
fab staging manage_bower
fab staging manage_collectstatic
fab staging update_autenticacao
fab staging update_consumer
fab staging update_psycopg2
fab staging atualiza
fab staging cria_links
fab staging atualiza_cron
fab staging restart_nginx_supervisor
```

# Atualização do sistema
Trocar staging por production de acordo com o ambiente.
```bash
fab staging git_update
fab staging manage_makemigrations
fab staging manage_migrate
fab staging manage_bower
fab staging manage_collectstatic
fab staging update_autenticacao
fab staging update_consumer
fab staging restart_nginx_supervisor
```