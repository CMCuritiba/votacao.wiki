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
```bash
fab staging bootstrap
fab staging git_update
```
