# Corte Limpo como app no iPhone (PWA)

Os dados ficam só no aparelho. Não há conta, banco de dados nem servidor: o GitHub guarda apenas o código do app.

## Arquivos (todos na mesma pasta, sem subpastas)

index.html · sw.js · manifest.webmanifest · icon-192.png · icon-512.png · icon-maskable-512.png · apple-touch-icon.png

## 1. Publicar no GitHub Pages

1. Entre em github.com e toque em **New repository**. Nome: `corte-limpo`. Marque **Public** e crie.
2. Na página do repositório: **Add file > Upload files**. Selecione os 7 arquivos acima de uma vez e toque em **Commit changes**.
   (No iPhone, o seletor de arquivos do Safari aceita escolher vários arquivos. Se travar, faça pelo computador arrastando os arquivos.)
3. **Settings > Pages**. Em *Build and deployment*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e **Save**.
4. Espere cerca de 1 minuto. O endereço será `https://SEU-USUARIO.github.io/corte-limpo/` (aparece no topo da tela de Pages).

O repositório precisa ser público no plano gratuito. Isso não expõe nada seu: o código é o mesmo para todos e os dados vivem só no celular de quem usa.

## 2. Instalar no iPhone

1. Abra o endereço no **Safari** (precisa ser o Safari, não o navegador de dentro de outro app).
2. Toque em **Compartilhar** (quadrado com seta) > **Adicionar à Tela de Início**. Em versões novas pode estar em "Ver mais".
3. Deixe o nome "Corte Limpo", mantenha ligado **Abrir como app da web** (se aparecer) e toque em **Adicionar**.
4. Abra pelo ícone azul CL. Ele abre em tela cheia, sem barra do navegador, e funciona sem internet depois do primeiro acesso.

## 3. Seus dados

- Os dados do atalho ficam separados dos do Safari. Se você já usou o app no Safari, gere o texto de backup na aba **Plano**, e restaure no app instalado (Plano > Restaurar backup). Depois use só o ícone.
- Apagar o app da tela inicial, limpar dados do Safari ou trocar de celular apaga o diário. Gere o backup de vez em quando e guarde, por exemplo, nas Notas.
- Um aluno que instalar o app tem os dados só no aparelho dele. O envio para você continua pelo texto de backup (aba Alunos).

## 4. Atualizar o app depois

Troque o `index.html` no repositório (Add file > Upload files, mesmo nome, Commit). Quem abrir o app com internet recebe a versão nova; às vezes só na segunda abertura. Se mudar ícones ou o manifesto, aumente o `VERSION` no começo do `sw.js` (de "v1" para "v2").

## Limites

- Instalar não gera app da App Store: é um atalho em tela cheia. Sem notificações push confiáveis e sem acesso a Apple Saúde.
- As fontes vêm do Google na primeira abertura com internet. Se faltarem, o app usa a fonte do sistema, sem outra diferença.
- Testei em Chromium simulando celular (instalação, offline, recarga, atualização). Não testei em um iPhone real: faça a instalação e confira o ícone e a abertura em tela cheia.
