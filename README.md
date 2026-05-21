# Guia completo: Windows como ambiente de desenvolvimento com WSL2

---

## Índice

- [A regra de ouro](#a-regra-de-ouro-resolve-90-dos-problemas)
- [Parte 1 — Instalação e configuração do WSL2](#parte-1--instalação-e-configuração-do-wsl2)
- [Parte 2 — Windows Terminal](#parte-2--windows-terminal)
- [Parte 3 — Tema Dracula no Windows Terminal](#parte-3--tema-dracula-no-windows-terminal)
- [Parte 4 — Zsh + Oh My Zsh + Powerlevel10k](#parte-4--zsh--oh-my-zsh--powerlevel10k)
- [Parte 5 — Java com SDKMAN](#parte-5--java-com-sdkman)
- [Parte 6 — Docker dentro do WSL2 (sem Docker Desktop)](#parte-6--docker-dentro-do-wsl2-sem-docker-desktop)
- [Parte 7 — PostgreSQL via Docker + DBeaver](#parte-7--postgresql-via-docker--dbeaver)
- [Parte 8 — IntelliJ IDEA para projetos Kotlin](#parte-8--intellij-idea-para-projetos-kotlin)
- [Parte 9 — VSCode para Angular](#parte-9--vscode-para-angular)
- [Parte 10 — Claude Code CLI](#parte-10--claude-code-cli)
- [Parte 11 — Teste de integração Backend + Frontend com Claude Code](#parte-11--teste-de-integração-backend--frontend-com-claude-code)
- [Parte 12 — Git e SSH](#parte-12--git-e-ssh)
- [Parte 13 — PowerToys](#parte-13--powertoys)
- [Parte 14 — Outros utilitários do Windows](#parte-14--outros-utilitários-do-windows)
- [Resumo da estrutura final](#resumo-da-estrutura-final)

---

## A regra de ouro (resolve 90% dos problemas)

**Projetos sempre dentro do filesystem do WSL** (`~/projetos/`), nunca em `/mnt/c/`.

Quando o projeto fica em `/mnt/c`, cada operação de arquivo cruza uma barreira de tradução Linux↔Windows, causando lentidão de 2x a 10x, hot reload quebrando, IntelliJ indexando devagar, e front não conseguindo chamar o back. Com os projetos dentro do WSL, esses problemas desaparecem.

---

## Parte 1 — Instalação e configuração do WSL2

### 1.1 Instalar o WSL2 com Ubuntu

Abre o PowerShell como **administrador** e roda:

```powershell
wsl --install
```

Reinicia o computador quando pedir. Após reiniciar, uma janela do WSL vai abrir **automaticamente** — isso é esperado. Ela vai baixar e instalar o Ubuntu, o que pode levar entre 5 e 20 minutos dependendo da internet. **Não feche essa janela e não reinicie o notebook durante esse processo.**

Quando terminar, vai pedir para criar usuário e senha do Ubuntu. Cria um nome de usuário (sem espaços, tudo minúsculo, ex: `jorge`) e uma senha. A senha não aparece enquanto você digita — isso é normal.

> **Por que Ubuntu?** É a distro com maior suporte a ferramentas de desenvolvimento, mais tutoriais disponíveis, e pacotes mais atualizados via `apt`. Para o uso com Kotlin, Docker e Angular é a escolha mais segura.

### 1.2 Configuração de teclado (US International)

Na instalação do Windows, selecione **US** como teclado padrão.
Após o Windows instalado, configure o US International:

**Settings → Time & Language → Language → English (United States) 
→ Options → Add a keyboard → United States-International**

Depois remove os outros layouts (US normal e ABNT2) — deixa só o US International.

O US International mantém todos os símbolos de programação no lugar correto
e adiciona suporte a acentos e ç via dead keys:

| Digite | Resultado |
|--------|-----------|
| `'` + `e` | é |
| `'` + `a` | á |
| `'` + `c` | ç |
| `~` + `a` | ã |
| `~` + `o` | õ |
| `^` + `e` | ê |
| `` ` `` + `a` | à (crase) |
| `'` + `espaço` | ' (apóstrofo normal) |

> A tecla `` ` `` fica no canto superior esquerdo (mesma tecla do `~` sem Shift).

### 1.3 Tela de boas-vindas do WSL

Após a instalação, pode aparecer uma janela de **"Welcome to Windows Subsystem for Linux"** com várias opções no menu esquerdo. Essa janela é apenas um guia informativo — **pode fechar sem configurar nada**.

### 1.4 Configurar limites de memória

Se a janela de boas-vindas tiver uma engrenagem de configurações, você pode configurar os limites de memória por lá diretamente. Caso contrário, cria manualmente o arquivo `C:\Users\SEU_USUARIO\.wslconfig`:

```ini
[wsl2]
memory=16GB
processors=4
swap=4GB
```

> **Por que limitar os processors para 4?** O WSL2 enxerga todos os threads do seu processador. Em compilações pesadas do Gradle, sem limite ele pode usar 100% da CPU deixando o Windows travado. 4 processadores reserva metade para o Windows. Se tiver um processador mais moderno com 12+ threads no notebook novo, pode aumentar para 8.

Após salvar o arquivo, roda no PowerShell:

```powershell
wsl --shutdown
```

Inicia o Ubuntu novamente pelo Windows Terminal.

---

## Parte 2 — Windows Terminal

### 2.1 Instalar o Windows Terminal

Abre a Microsoft Store, busca por **Windows Terminal** e instala.

### 2.2 Configurar o Ubuntu como perfil padrão

Abre o Windows Terminal → clique na seta ao lado do `+` → Settings → Startup → Default profile → seleciona **Ubuntu**.

### 2.3 Remover o perfil Ubuntu duplicado

O Windows Terminal pode criar dois perfis Ubuntu — um gerado pelo WSL2 e outro pela Microsoft Store. São a mesma distro. Para remover o duplicado, abre o `settings.json` (Settings → Open JSON file) e no perfil com `source: "CanonicalGroupLimited..."` adiciona `"hidden": true`:

```json
{
    "guid": "{51855cb2-8cce-5362-8f54-464b92b32386}",
    "hidden": true,
    "name": "Ubuntu",
    "source": "CanonicalGroupLimited.Ubuntu_79rhkp1fndgsc"
}
```

---

## Parte 3 — Tema Dracula no Windows Terminal

Acessa **windowsterminalthemes.dev**, escolhe o tema com preview em tempo real e clica em **"Add scheme"** — ele adiciona automaticamente no `settings.json`.

Se preferir adicionar manualmente, abre o `settings.json` e cola dentro da seção `"schemes"`:

```json
{
  "name": "Dracula",
  "black": "#000000",
  "red": "#ff5555",
  "green": "#50fa7b",
  "yellow": "#f1fa8c",
  "blue": "#bd93f9",
  "purple": "#ff79c6",
  "cyan": "#8be9fd",
  "white": "#bbbbbb",
  "brightBlack": "#555555",
  "brightRed": "#ff5555",
  "brightGreen": "#50fa7b",
  "brightYellow": "#f1fa8c",
  "brightBlue": "#bd93f9",
  "brightPurple": "#ff79c6",
  "brightCyan": "#8be9fd",
  "brightWhite": "#ffffff",
  "background": "#1e1f29",
  "foreground": "#f8f8f2",
  "selectionBackground": "#44475a",
  "cursorColor": "#bbbbbb"
}
```

Depois no perfil do Ubuntu dentro de `"profiles" → "list"` adiciona:

```json
"colorScheme": "Dracula"
```

---

## Parte 4 — Zsh + Oh My Zsh + Powerlevel10k

### 4.1 Instalar dependências

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y zsh git curl wget fonts-powerline unzip zip
```

> **Por que `unzip` e `zip` aqui?** O SDKMAN (Parte 6) exige o `unzip` para funcionar. Instalando agora evita um erro na instalação do SDKMAN mais adiante.

### 4.2 Instalar Oh My Zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Se aparecer a mensagem `The $ZSH folder already exists` significa que já está instalado — pode ignorar e continuar.

Se não perguntou para trocar o shell para zsh, verifica com:

```bash
echo $SHELL
```

Se retornar `/bin/bash`, troca manualmente:

```bash
chsh -s $(which zsh)
```

Fecha o terminal e abre de novo. Se aparecer um menu do zsh perguntando o que fazer, digita **q** para sair. Depois roda:

```bash
cp ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc
source ~/.zshrc
```

### 4.3 Instalar a fonte MesloLGS NF

Necessária para o Powerlevel10k renderizar os ícones e símbolos corretamente. Baixa as 4 fontes em:

```
https://github.com/romkatv/powerlevel10k#meslo-nerd-font-patched-for-powerlevel10k
```

Instala no **Windows** (clique duplo → Install em cada fonte). Depois no Windows Terminal → Settings → Ubuntu → Appearance → Font face → seleciona **MesloLGS NF**.

### 4.4 Instalar o Powerlevel10k

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
```

> Este comando é rodado diretamente no terminal do Ubuntu — não precisa de nenhuma configuração prévia além do Oh My Zsh instalado.

Abre o `.zshrc`:

```bash
nano ~/.zshrc
```

Encontra a linha `ZSH_THEME` e troca para:

```bash
ZSH_THEME="powerlevel10k/powerlevel10k"
```

Salva com `Ctrl+O`, `Enter`, `Ctrl+X` e recarrega:

```bash
source ~/.zshrc
```

O wizard do Powerlevel10k vai iniciar automaticamente. A setinha verde/vermelha que aparece no prompt indica o **exit code do último comando** — verde = sucesso, vermelho = erro.

### 4.5 Instalar plugins do Oh My Zsh

```bash
# Sugere comandos baseado no histórico
git clone https://github.com/zsh-users/zsh-autosuggestions \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# Colore comandos válidos/inválidos
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

No `~/.zshrc`, encontra `plugins=(git)` e troca por:

```bash
plugins=(git zsh-autosuggestions zsh-syntax-highlighting docker)
```

Recarrega: `source ~/.zshrc`

---

## Parte 5 — Java com SDKMAN

### 5.1 Instalar o SDKMAN

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

> **O que é o `source` aqui?** Carrega o SDKMAN na sessão atual do terminal sem precisar fechar e abrir. O SDKMAN já adiciona esse comando automaticamente no `~/.zshrc`, então nas próximas vezes que abrir o terminal ele já estará disponível.

Verifica se as linhas foram adicionadas ao `~/.zshrc`:

```bash
tail -5 ~/.zshrc
```

Deve conter:

```bash
export SDKMAN_DIR="$HOME/.sdkman"
[[ -s "$HOME/.sdkman/bin/sdkman-init.sh" ]] && source "$HOME/.sdkman/bin/sdkman-init.sh"
```

> **O que essas linhas fazem?** A primeira define onde o SDKMAN está instalado. A segunda verifica se o arquivo de inicialização existe antes de carregá-lo — evita erros caso o arquivo não exista por algum motivo.

### 5.2 Instalar Java 21

```bash
sdk install java 21.0.3-tem
```

Para ver e trocar a versão padrão quando tiver múltiplas instaladas:

```bash
sdk list java | grep installed
sdk default java 21.0.3-tem
java -version
```

> **Por que Java 21?** É a versão LTS (Long Term Support) atual, suportada até 2029 e usada em produção pela maioria das empresas. Versões mais novas sem LTS não são recomendadas para projetos profissionais.

> **Kotlin via SDKMAN é opcional** — não precisa instalar. O IntelliJ já vem com o compilador Kotlin embutido e o Gradle gerencia tudo automaticamente. O `kotlin` via SDKMAN só seria útil para compilar arquivos `.kt` direto no terminal sem IDE, o que no dia a dia não faz sentido.

---

## Parte 6 — Docker dentro do WSL2 (sem Docker Desktop)

### Por que esse processo de instalação é longo?

Existem duas formas de instalar o Docker no Ubuntu:

**Forma simples:** `sudo apt install docker.io` — instala a versão empacotada pela Canonical, que pode estar meses desatualizada.

**Forma correta (usada aqui):** adicionar o repositório oficial da Docker Inc. — garante sempre a versão mais recente, com os plugins modernos (`docker compose` v2 em vez do antigo `docker-compose`), e comportamento consistente com servidores de produção. Vale fazer uma vez só.

### 6.1 Instalar o Docker Engine

```bash
sudo apt remove docker docker-engine docker.io containerd runc 2>/dev/null

sudo apt install -y ca-certificates curl gnupg lsb-release

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 6.2 Configurar para usar sem sudo

```bash
sudo usermod -aG docker $USER
```

> Se o `groupadd docker` retornar vermelho no prompt, não é problema — significa que o grupo já existe (o instalador do Docker cria automaticamente). Para confirmar: `getent group docker` — seu usuário deve aparecer no resultado.

> O comando `newgrp docker` pode não funcionar no zsh — não é necessário. Fecha o terminal e abre de novo para aplicar o grupo.

Testa:

```bash
docker run hello-world
```

### 6.3 Docker iniciando automaticamente

O Ubuntu no WSL2 usa systemd por padrão, que inicia o Docker automaticamente ao abrir o terminal. Para verificar:

```bash
systemctl is-enabled docker
```

**Deixar ativado é a boa prática** para desenvolvimento — o consumo em idle é baixo (~200-300 MB) e a conveniência compensa. Com 32 GB de RAM o impacto é irrelevante.

Para validar o consumo real, roda no PowerShell do Windows:

```powershell
Get-Process vmmem | Select-Object CPU, WorkingSet
```

O `WorkingSet` em bytes dividido por 1024 duas vezes = MB usados pelo WSL2 inteiro.

Se quiser desabilitar o start automático (**opcional**):

```bash
sudo systemctl disable docker
```

Para iniciar manualmente quando precisar: `sudo service docker start`

---

## Parte 7 — PostgreSQL via Docker + DBeaver

### 7.1 Subir PostgreSQL com Docker

```bash
mkdir -p ~/docker/postgres

docker run -d \
  --name postgres \
  --restart unless-stopped \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=devdb \
  -p 5432:5432 \
  -v ~/docker/postgres:/var/lib/postgresql/data \
  postgres:16
```

Verifica se subiu: `docker ps`

### 7.2 Instalar o DBeaver no Windows

Baixa em `dbeaver.io` e instala normalmente no Windows.

Para conectar:
- Host: `localhost`
- Port: `5432`
- Database: `devdb`
- User: `postgres`
- Password: `postgres`

O Docker no WSL2 expõe as portas automaticamente para o Windows via `localhost`.

---

## Parte 8 — IntelliJ IDEA para projetos Kotlin

### 8.1 Instalação e abertura de projetos

Instala o IntelliJ IDEA normalmente no Windows (jetbrains.com). Os projetos ficam dentro do WSL e o IntelliJ acessa via `\\wsl$`.

Para abrir um projeto: **File → Open** e navega para:

```
\\wsl$\Ubuntu\home\SEU_USUARIO\projetos\meu-backend
```

Dica: dentro do terminal do Ubuntu, `explorer.exe .` abre o Explorer do Windows já na pasta atual — facilita copiar o caminho.

### 8.2 Criar projeto Spring Boot via terminal

**Forma recomendada** — direto no terminal do Ubuntu sem precisar baixar no Windows:

```bash
curl https://start.spring.io/starter.zip \
  -d type=gradle-project \
  -d language=kotlin \
  -d bootVersion=3.4.5 \
  -d javaVersion=21 \
  -d groupId=com.exemplo \
  -d artifactId=meu-backend \
  -d name=meu-backend \
  -d packageName=com.exemplo.meubackend \
  -d dependencies=web \
  -o meu-backend.zip

unzip meu-backend.zip -d meu-backend
rm meu-backend.zip
```

Se preferir a interface visual do start.spring.io, gera o zip no navegador do Windows e move:

```bash
mv /mnt/c/Users/SEU_USUARIO/Downloads/meu-backend.zip ~/projetos/
cd ~/projetos
unzip meu-backend.zip -d meu-backend
rm meu-backend.zip
```

### 8.3 Configurar o SDK do Java no IntelliJ

File → Project Structure → SDKs → `+` → Add JDK from disk → navega para:

```
\\wsl$\Ubuntu\home\SEU_USUARIO\.sdkman\candidates\java\current
```

Depois em Project → SDK → seleciona **21**.

Faz o **Reload Gradle** (aba Gradle → botão refresh).

### 8.4 Configurar o terminal do IntelliJ para usar o WSL

File → Settings → Tools → Terminal → Shell path:

```
C:\Windows\System32\wsl.exe
```

### 8.5 Configurar zoom com Ctrl+Scroll

Settings (`Ctrl+Alt+S`) → Editor → General → marca **"Change font size with Ctrl+Mouse Wheel"**.

### 8.6 Warnings sobre Kotlin e Spring Boot (falsos positivos)

Em versões recentes do IntelliJ (2026.1+), podem aparecer dois warnings relacionados à classe principal da aplicação. Ambos são **falsos positivos** — o código está correto e a aplicação roda normalmente. Veja como resolver cada um:

**Warning 1: "Kotlin Spring compiler plugin is not configured for the module"**

Aparece no banner vermelho no topo do editor. Clica na **engrenagem** no canto direito do banner → seleciona **"Disable inspection"**. O warning some sem alterar nenhuma configuração do projeto.

**Warning 2: Erro vermelho na classe com @SpringBootApplication**

A mensagem é: *"Classes annotated with '@SpringBootApplication' could be implicitly subclassed and must not be final"*.

**Por que acontece:** em Kotlin, toda classe é `final` por padrão. O Spring precisa criar subclasses em tempo de execução (proxy CGLIB). O plugin `kotlin-spring` no `build.gradle` já resolve isso automaticamente durante a compilação — o warning é um falso positivo introduzido na versão 2026.1 do IntelliJ, que tornou a inspeção mais rigorosa sem integrar corretamente com o plugin.

**O que não funciona:**
- Adicionar `open` na classe — gera outro warning dizendo que é redundante
- Reload Gradle + Invalidate Caches — warnings persistem

**O que funciona:**

Settings (`Ctrl+Alt+S`) → Editor → Inspections → busca por **"Final declaration can't be overridden at runtime"** → desmarca a inspeção.

O código não precisa de nenhuma alteração — estava correto desde o início.

### 8.7 Plugins visuais do IntelliJ

Instala em **File → Settings → Plugins**:

- **Dracula Theme** — tema de cores
- **Atom Material Icons** — ícones de arquivos e pastas

Após instalar, reinicia o IntelliJ quando solicitado. Para ativar o tema: **File → Settings → Appearance & Behavior → Appearance → Theme → Dracula**.

> **Não instalar o Material Theme UI junto** — ele sobrescreve o Dracula Theme e são sistemas incompatíveis. O Atom Material Icons funciona independente e complementa o Dracula Theme perfeitamente.

---

## Parte 9 — VSCode para Angular

### 9.1 Instalar VSCode no Windows

Baixa em `code.visualstudio.com` e instala.

### 9.2 Instalar a extensão WSL

No VSCode, `Ctrl+Shift+X` → busca **WSL** (Microsoft) → instala.

### 9.3 Instalar Node.js com nvm

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.zshrc
nvm install --lts
nvm use --lts
node -v
npm -v
npm install -g @angular/cli
```

### 9.4 Criar e abrir projeto Angular

```bash
cd ~/projetos
ng new meu-frontend
cd meu-frontend
code .
```

O `code .` abre o VSCode no Windows conectado ao WSL — confirma que está funcionando pelo `[WSL: Ubuntu]` no canto inferior esquerdo.

### 9.5 Problema de rede: Angular chamando o backend (IMPORTANTE)

**Por que acontece:** o browser roda no Windows. Quando o Angular faz uma chamada para `http://localhost:8080`, ela parte do Windows tentando acessar a porta 8080 do Windows — não do WSL2 onde o backend está rodando.

```
Browser (Windows)
  └─ GET http://localhost:8080 ──► Windows (não encontra) ✗
```

**A solução correta é configurar um proxy no Angular dev server:**

```
Browser (Windows)
  └─ GET /api/... ──► ng serve WSL2 :4200
                          └─ proxy ──► backend WSL2 :8080 ✅
```

Cria o arquivo `proxy.conf.json` na raiz do projeto Angular:

```json
{
  "/api": {
    "target": "http://localhost:8080",
    "secure": false,
    "changeOrigin": true
  }
}
```

No `angular.json`, dentro de `"serve" → "options"` adiciona:

```json
"proxyConfig": "proxy.conf.json"
```

Nas chamadas HTTP do Angular, usa URLs relativas:

```typescript
// Em vez de:
http://localhost:8080/api/produtos

// Usa:
/api/produtos
```

> Quando for usar o Claude Code para criar as telas do frontend, inclua no prompt que o projeto usa proxy e que as chamadas devem ser feitas com URLs relativas (`/api/...`), não com `http://localhost:8080`. Isso evita problemas de conexão com o backend.

---

## Parte 10 — Claude Code CLI

Instala **após** configurar o Node.js (Parte 9.3), pois usa npm:

```bash
npm install -g @anthropic-ai/claude-code
```

> **CLI vs Plugin do IntelliJ:** o CLI é a forma principal e mais poderosa — tem acesso completo ao filesystem, consegue ler, editar e criar arquivos, rodar comandos e ver o output do Gradle. O plugin do IntelliJ é mais limitado, funciona como chat dentro da IDE. Use o CLI no terminal integrado do IntelliJ (que já está configurado para o WSL).

---

## Parte 11 — Teste de integração Backend + Frontend com Claude Code

Após ter o backend e o frontend criados, use o Claude Code para criar um endpoint no back e uma tela no front que valide a integração entre os dois.

### 11.1 Criar endpoint no backend

Abre o terminal integrado do IntelliJ (que já está no WSL), navega até o projeto e inicia o Claude Code:

```bash
cd ~/projetos/meu-backend
claude
```

Cola o seguinte prompt:

```
Crie um endpoint GET em /api/status que retorne um JSON com as seguintes informações:
- status: "online"
- app: nome da aplicação
- timestamp: data e hora atual no formato ISO 8601
- version: "1.0.0"

O endpoint deve ser criado seguindo boas práticas REST com Kotlin e Spring Boot.
Crie o Controller, um data class para o response e registre a rota corretamente.
```

### 11.2 Criar tela de integração no frontend

Abre o terminal integrado do VSCode (que já está no WSL via extensão WSL), navega até o projeto Angular e inicia o Claude Code:

```bash
cd ~/projetos/meu-frontend
claude
```

Cola o seguinte prompt:

```
Crie uma tela em Angular que consuma o endpoint GET /api/status do backend.

Requisitos:
- Exibir um botão "Verificar Status do Backend"
- Ao clicar, fazer uma chamada HTTP para /api/status (URL relativa, pois o projeto usa proxy)
- Se o backend estiver online, exibir os dados do JSON retornado de forma organizada
- Se o backend estiver fora ou retornar erro, exibir uma mensagem amigável informando que o backend está indisponível, sem lançar erro na tela
- Usar HttpClient do Angular para as chamadas
- O componente deve ser standalone se o projeto usar standalone components

Lembre que o projeto está configurado com proxy em proxy.conf.json apontando /api para http://localhost:8080, então não use URLs absolutas nas chamadas HTTP.
```

---

## Parte 12 — Git e SSH

### 12.1 Verificar configurações atuais

Antes de configurar, verifica o que já está definido:

```bash
git config --global --list
```

### 12.2 Configuração global

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
git config --global core.autocrlf false
git config --global init.defaultBranch main
```

### 12.3 Configurar SSH para GitHub/GitLab

```bash
ssh-keygen -t ed25519 -C "seu@email.com"
cat ~/.ssh/id_ed25519.pub
```

Copia a linha **completa** incluindo o email no final — exemplo:

```
ssh-ed25519 AAAAC3Nz...BevsS seu@email.com
```

Adiciona no GitHub em **Settings → SSH and GPG keys → New SSH key**.

> A chave **pública** (`.pub`) é segura para compartilhar — é exatamente o que você distribui para servidores e plataformas. O que nunca deve ser compartilhado é a chave **privada** (`id_ed25519` sem `.pub`).

Na primeira conexão com o GitHub vai aparecer uma pergunta de confirmação do host — digita **yes**. Isso só acontece uma vez.

---

## Parte 13 — PowerToys

### 13.1 Instalação

O winget pode não estar disponível em instalações limpas do Windows 10. Nesse caso, baixa diretamente o instalador `.exe` em:

```
github.com/microsoft/PowerToys/releases
```

Baixa o arquivo `PowerToysSetup-x.xx.x-x64.exe` e instala normalmente.

> Para ter o winget disponível no futuro, instala o **App Installer** pela Microsoft Store — o winget vem junto com ele.

### 13.2 Funcionalidades essenciais para dev

**Command Palette** (`Alt+Space`) — equivalente ao Spotlight do Mac. Lança apps, busca arquivos, executa comandos e faz cálculos sem tirar as mãos do teclado.

**FancyZones** — divide a tela em zonas customizadas. Ex: IntelliJ na esquerda, terminal embaixo, DBeaver na direita.

**Workspaces** — salva conjuntos de apps em posições específicas e abre tudo de uma vez.

**Text Extractor** (`Win+Shift+T`) — copia texto de qualquer lugar da tela, inclusive de imagens.

---

## Parte 14 — Outros utilitários do Windows

### Clipboard History (histórico de área de transferência)

Ativa com **Win+V** — na primeira vez vai pedir para habilitar. Após ativado, `Win+V` mostra tudo que você copiou e permite colar qualquer item anterior.

### WinRAR

Instala via winget no PowerShell:

```powershell
winget install --id RARLab.WinRAR
```

> O Windows extrai `.zip`, `.tar`, `.gz` e `.rar` nativamente pelo Explorer
> sem precisar do WinRAR. Instale apenas se precisar **criar** arquivos `.rar`.

### Alias úteis no ~/.zshrc

Adiciona ao final do `~/.zshrc`:

```bash
# Docker
alias dps="docker ps"
alias dpa="docker ps -a"
alias dlogs="docker logs -f"

# Git
alias gs="git status"
alias ga="git add ."
alias gc="git commit -m"
alias gp="git push"
alias gl="git log --oneline --graph"

# Navegação
alias proj="cd ~/projetos"
alias back="cd ~/projetos/meu-backend"
alias front="cd ~/projetos/meu-frontend"

# Gradle
alias gw="./gradlew"
alias gwb="./gradlew build"
alias gwr="./gradlew bootRun"
```

Recarrega: `source ~/.zshrc`

---

## Resumo da estrutura final

```
Windows
├── IntelliJ IDEA       → projetos Kotlin/Spring Boot via \\wsl$
├── VSCode              → projetos Angular via extensão WSL (code .)
├── DBeaver             → conecta em localhost:5432 (Docker WSL2)
├── Windows Terminal    → gerencia o Ubuntu
└── PowerToys           → produtividade (Command Palette, FancyZones)

WSL2 Ubuntu
├── ~/projetos/
│   ├── meu-backend/    → Kotlin/Spring Boot
│   └── meu-frontend/   → Angular
├── Docker Engine       → sem Docker Desktop
│   └── postgres:16     → dados persistentes em ~/docker/postgres
├── Java 21 via SDKMAN
├── Node.js via nvm
├── Angular CLI
├── Claude Code CLI
└── Zsh + Oh My Zsh + Powerlevel10k
```