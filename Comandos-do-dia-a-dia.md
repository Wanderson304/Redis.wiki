**Comandos do dia a dia**

Conectar no Redis <br>
- redis-cli

[[Obs:]] se você configurou uma senha para o redis então após se conectar você precisa se autenticar usando o comando: auth sua_senha [Enter]

Se autenticar após logar conectar <br>
- auth sua_senha

Testar exação do redis
- ping <br>

Conectar no servidor de outro server <br>
- redis-cli -h ip_servidor_remoto -p 6379 -a "senha_do_redes" 

Exibir informações do servidor <br>
- INFO 