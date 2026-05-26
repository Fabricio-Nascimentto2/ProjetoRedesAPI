# 🌐 Infraestrutura de Redes com Proxy Reverso e API REST

## 👥 Integrantes
* Fabricio Nascimento

## 🖥️ Topologia de Rede & IPs
* **Cliente (Máquina Física - Doctor):** IP da rede local.
* **VM 1 (Proxy Reverso - Nginx):** `192.168.1.6` (Modo Bridge)
* **VM 2 (Back-End - Laravel & PostgreSQL):** `192.168.1.8` (Modo Bridge)

---

## 🚀 Guia de Execução

### 1. Configuração do Proxy (VM 1)
* O arquivo de configuração presente em `nginx/api.conf` deve ser inserido em `/etc/nginx/sites-available/api.conf`.
* Deve-se desativar o host padrão removendo o link simbólico de `/etc/nginx/sites-enabled/default`.
* Ative o novo host criando o link para `sites-enabled` com:
  `sudo ln -s /etc/nginx/sites-available/api.conf /etc/nginx/sites-enabled/`
* Reinicie o serviço com `sudo systemctl restart nginx`.

### 2. Rodando a API (VM 2)
1. Acesse a pasta da aplicação `/var/www/minha-api` e configure o arquivo `.env` com as credenciais do PostgreSQL local.
2. Certifique-se de que as migrações foram executadas: `php artisan migrate`
3. Inicie o servidor interno do Artisan: `php artisan serve --host=0.0.0.0 --port=8000`

### 3. Testando o Acesso
Abra o navegador na máquina física e realize uma requisição HTTP para o endereço do proxy: `http://192.168.1.6/clientes`.
