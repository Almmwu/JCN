[LEIA-ME_google_drive.md](https://github.com/user-attachments/files/36546235/LEIA-ME_google_drive.md)
# JCN com login e Google Drive

Arquivo: `jcn_google_drive.html` (uma única página). Ele NÃO funciona dentro do link do Claude: precisa ser hospedado num endereço https seu.

## 1. Criar o acesso ao Google (uma vez, ~10 min)
1. Entre em https://console.cloud.google.com com a conta qualidade.jcn@gmail.com e crie um projeto chamado "JCN".
2. Menu "APIs e serviços" > "Biblioteca" > pesquise "Google Drive API" > Ativar.
3. "APIs e serviços" > "Tela de permissão OAuth": tipo "Externo"; nome do app "JCN"; e-mail de suporte; em "Usuários de teste" adicione qualidade.jcn@gmail.com. Escopos: `.../auth/drive.file` e `.../auth/userinfo.email`.
4. "Credenciais" > "Criar credenciais" > "ID do cliente OAuth" > tipo "Aplicativo da Web". Em "Origens JavaScript autorizadas" coloque o endereço onde vai hospedar (ex.: https://SEUUSUARIO.github.io). Copie o ID gerado (termina com .apps.googleusercontent.com).

## 2. Colocar o ID no arquivo
Abra `jcn_google_drive.html` num editor de texto, procure a linha
`const GCLIENT='';`
e cole o ID entre as aspas. Se quiser liberar outras contas, edite `GEMAILS`.

## 3. Hospedar (escolha um)
- GitHub Pages: crie um repositório, envie o arquivo renomeado para `index.html` e ative Settings > Pages.
- Netlify Drop (app.netlify.com/drop): arraste a pasta com o arquivo.
O endereço final precisa ser o mesmo informado na origem autorizada do passo 1.4.

## 4. Usar
Abra o endereço, toque em "Entrar com Google" e use a conta autorizada. A partir daí:
- cada PDF gerado vai para a pasta "JCN Certificados" do Drive;
- o backup `BACKUP_JCN.json` é atualizado sozinho (1 min após a última alteração);
- na aba PDF há "Fazer backup agora" e "Restaurar backup do Drive".
No celular: menu do navegador > "Adicionar à tela inicial".

## Observações
- O app só enxerga arquivos criados por ele mesmo (escopo drive.file); não lê o resto do seu Drive.
- O login vale ~1 hora; depois, toque em "Entrar / reconectar" (aba PDF). Os dados locais continuam salvos.
- Em modo "Teste" no Google, só os usuários de teste cadastrados conseguem entrar.
