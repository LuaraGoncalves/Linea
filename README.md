# Linea

Agenda com frontend em Vue.js e backend em ASP.NET Core para organizar tarefas, anotações e lembretes, com visual de caderno de recortes e modo noturno. Abre sem login e guarda as anotações no navegador; a conta é opcional para acessar anotações em outros aparelhos.

## Como rodar

A API é necessária apenas para entrar em uma conta e salvar nela. Em um terminal, suba a API em modo de desenvolvimento:

```powershell
dotnet run --project Agenda.API\Agenda.API.csproj --urls http://localhost:5047
```

Em outro terminal, suba o frontend:

```powershell
cd Agenda.Web
npm install
npm run dev
```

Abra:

```text
http://127.0.0.1:5173/
```

O frontend local usa o proxy do Vite para chamar a API. Em produção, configure a variável `VITE_API_BASE_URL` com a URL do backend.

## Login de teste

Quando a API roda em modo de desenvolvimento, ela cria automaticamente este usuário de teste:

```text
E-mail: teste@agenda.local
Senha: Teste1
```

Esse login é apenas para teste local. Em produção, o usuário deve criar uma conta pelo próprio site.

## Visual e temas

O Linea tem o visual de um caderno de recortes: papel creme com textura, página
kraft para a lista, folha pautada com furos de fichário para escrever, anotações
presas com fita adesiva e letra de máquina de escrever (Courier Prime) com títulos
manuscritos (Caveat). As fontes vêm do Google Fonts; sem internet, o navegador usa
fontes parecidas do sistema.

O botão de lua/sol, no topo da agenda e na tela de login, alterna entre o modo
claro e o **modo noturno**. Na primeira visita, o Linea segue o tema do sistema;
depois que a pessoa escolhe, a preferência fica salva neste navegador. O tema é
aplicado antes de a página carregar, sem piscar em branco.

As cores dos dois temas ficam em `Agenda.Web/src/styles/theme.css`, como variáveis
CSS. Para ajustar a paleta, altere apenas esse arquivo.

## Atalhos e acessibilidade

- **Ctrl+S** (ou **⌘S** no Mac) salva a anotação aberta. Enquanto houver
  alterações não salvas, a folha mostra essa dica ao lado do status.
- O topo mostra a data de hoje e os contadores de pendentes, atrasadas e
  concluídas, que também funcionam como filtros.
- Com a opção do sistema de reduzir movimento, as animações de troca de folha
  e de abertura ficam desligadas.

## Armazenamento

Na primeira visita sem conta, o Linea abre com uma anotação de exemplo
(**Boas-vindas ao Linea**) que explica o básico. Ela é uma anotação comum: pode
ser editada, concluída ou apagada, e não volta depois de apagada. Quem já tem
anotações neste navegador não recebe o exemplo.

Sem conta, **Salvar** guarda a anotação no `localStorage` deste navegador, sem
consultar a API. Não são cookies. Limpar os dados do site, trocar de navegador
ou usar uma janela anônima pode deixar essas anotações indisponíveis.
Depois de a página carregar, o modo local não depende do backend; o projeto
não oferece instalação PWA nem garante abrir a página sem internet.

O botão **Entrar** abre o acesso opcional. Na conta, **Salvar** usa o servidor.
As anotações locais e as da conta ficam separadas. **Levar anotações para minha
conta** transfere as locais apenas por escolha do usuário, removendo cada cópia
local somente depois da confirmação do servidor. Falhas mantêm as restantes no
navegador. Repetir a transferência não duplica a mesma anotação nessa conta.
Se a cópia da conta já tiver outro conteúdo, a local é preservada para conferência.
Um rascunho novo ainda não salvo fica no modo local até ser salvo.

Rascunhos são guardados durante a edição, separados por conta e pelo modo local.
Eles podem ser retomados ao trocar de anotação ou recarregar, mas não substituem
o botão **Salvar**. Sair da conta volta ao modo local, sem copiar dados da conta.

No celular, a lista e a folha são vistas separadas. Os filtros e a busca permitem
encontrar pendentes, anotações de hoje, concluídas e textos nos detalhes.
A exclusão pede confirmação e o som de trocar folhas vem desativado.

## Testes do frontend

```powershell
cd Agenda.Web
npm test
npm run build
```

Os testes usam o executor nativo do Node.js. Eles verificam armazenamento local,
isolamento dos rascunhos e erros/prazos das chamadas HTTP com respostas simuladas.
O visual (temas, layout no celular) não tem testes automáticos; confira no navegador.

## Dados da agenda

Sem banco configurado, os usuários e as anotações ficam salvos localmente no arquivo:

```text
Agenda.API\App_Data\agenda-data.json
```

Esse arquivo fica no `.gitignore`, porque pode guardar dados pessoais de quem usa a agenda.

Em produção, configure `DATABASE_URL` com a connection string do Neon PostgreSQL. Quando essa variável existe, a API usa o banco PostgreSQL e cria as tabelas automaticamente.

## JWT

A API usa JWT assinado para proteger as rotas da agenda. Em desenvolvimento, a chave é temporária e criada quando a API liga. Em produção, configure uma variável de ambiente:

```powershell
$env:AGENDA_JWT_SECRET="troque-por-uma-chave-grande-e-segura-com-mais-de-32-caracteres"
```

## Variáveis de ambiente

Backend:

```env
ASPNETCORE_ENVIRONMENT=Production
AGENDA_JWT_SECRET=sua-chave-grande-e-segura
DATABASE_URL=sua-connection-string-do-neon
Cors__AllowedOrigins__0=https://sua-url-da-vercel.vercel.app
```

Frontend:

```env
VITE_API_BASE_URL=https://sua-api-do-render.onrender.com
```
