Welcome to the zabbix_nps_radius wiki!

Objetivo é Monitorar o serviço de autenticação do NPS(Network Policy Server) do Windows. É necessário criar um usuário, uma chave secret e políticas que permitam a autenticação no Radius, após essa etapa basta implementar um script em Shell no próprio servidor Linux do Zabbix server e capturar o retorno dele através de um item de checagem externa no Zabbix. Nessa implementação de monitoramento já estamos levando em conta que o serviço de autenticação já esta funcionando na estrutura de network em questão.

S.O: CentOS Linux 7 (Core)
Zabbix: 4.2.6
