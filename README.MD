dotnet add package Microsoft.EntityFrameworkCore
# REQUISITOS FUNCIONAIS

 ( X ) CAPTURAR TELA DO USUARIO LOCAL TODA VEZ QUE ABRE O "Navegador".
 ( X ) CAPTURAR NAVEGADOR ABERTO E URL DO USUARIO.
 ( X ) SALVA INFORMACOES NO BANCO DE DADOS COMO URL E NAVEGADOR ABERTO.
 (  ) USUARIO BUSCA REGISTROS.

# REQUISITOS NÃO FUNCIONAIS 
 ( ) CONECTAR AO POSGRESQL.

 ( ) TENTAR USAR WEBSOCKETS PARA NOTIFICAR TODA VEZ QUE O USUARIO TIVER UMA ACAO.



1. Inicalmente captura atividade do usuario no navegador e mostra no console.

2. Integrar ao banco de dados PostgreSQL e salvar as informacões.

3. "Tentar" Integrar com Whatsapp usando webSockets

    # FUNCIONALIDADES WHATSAPP

    - Gerar QRCode no terminal.
    - Devolver mensagem para o usuario se estiver Conectado.

    - Enviar mensagem para o whatsapp conectado toda vez que o usuario acessar o navegador Algo tipo "URL acessou Navegador, meio que o whatsapp vai ficar acompanhando e enviar notificacoes pelo whatsApp".

 //COMO RODAR

 1. Abrir Windows PowerShell.
 2. acessar pasta do projeot.
 3. rodar: "dotnet run".