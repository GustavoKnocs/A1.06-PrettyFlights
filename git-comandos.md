# Catálogo de Comandos Git

## ⚙️ Configuração e Inicialização

### 1. `git config`
Define configurações do Git a nível local ou global (nome de usuário, e-mail, editor padrão).
* **Exemplo 1:** `git config --global user.name "Seu Nome"` (Define o nome global).
* **Exemplo 2:** `git config --global user.email "seu@email.com"` (Define o e-mail global).

### 2. `git init`
Inicializa um novo repositório Git em um diretório existente.
* **Exemplo 1:** `git init` (Inicializa o repositório padrão).
* **Exemplo 2:** `git init -b main` (Inicializa já definindo a branch inicial como `main`).

### 3. `git clone`
Cria uma cópia local de um repositório remoto.
* **Exemplo 1:** `git clone https://github.com/usuario/repo.git` (Clona o repositório inteiro).
* **Exemplo 2:** `git clone -b develop https://github.com/usuario/repo.git` (Clona diretamente na branch `develop`).

## ��� Mudanças Básicas

### 4. `git status`
Exibe o estado da árvore de trabalho e da área de preparação (staging), mostrando quais arquivos foram modificados.
* **Exemplo 1:** `git status` (Exibe o status completo).
* **Exemplo 2:** `git status -s` (Exibe o status em formato resumido/curto).

### 5. `git add`
Adiciona as alterações de arquivos específicos (ou todos) à área de preparação para o próximo commit.
* **Exemplo 1:** `git add index.html` (Adiciona um arquivo específico).
* **Exemplo 2:** `git add .` (Adiciona todos os arquivos modificados no diretório atual).

### 6. `git commit`
Grava as alterações da área de preparação no histórico do repositório.
* **Exemplo 1:** `git commit -m "feat: adiciona login"` (Cria um commit com a mensagem especificada).
* **Exemplo 2:** `git commit -am "fix: corrige erro no header"` (Adiciona arquivos modificados e commita em um único comando).

### 7. `git restore`
Restaura arquivos na árvore de trabalho ou remove da área de preparação.
* **Exemplo 1:** `git restore arquivo.txt` (Desfaz modificações não "staged" no arquivo).
* **Exemplo 2:** `git restore --staged arquivo.txt` (Remove o arquivo da área de preparação, voltando-o para modificado).

## ��� Ramificação e Mesclagem (GitFlow Específicos)

### 8. `git branch`
Lista, cria ou exclui branches.
* **Exemplo 1:** `git branch` (Lista todas as branches locais).
* **Exemplo 2:** `git branch -d feature/login` (Deleta a branch especificada de forma segura).

### 9. `git checkout`
Alterna entre branches ou restaura arquivos da árvore de trabalho.
* **Exemplo 1:** `git checkout develop` (Muda para a branch `develop`).
* **Exemplo 2:** `git checkout -b feature/pagamento` (Cria a branch e já muda para ela).

### 10. `git switch`
Uma alternativa moderna e dedicada exclusivamente para trocar de branches (evitando a ambiguidade do checkout).
* **Exemplo 1:** `git switch main` (Muda para a branch `main`).
* **Exemplo 2:** `git switch -c hotfix/1.0.1` (Cria e muda para a nova branch).

### 11. `git merge`
Mescla o histórico de uma branch na branch atual.
* **Exemplo 1:** `git merge feature/login` (Tenta fazer um fast-forward merge, se possível).
* **Exemplo 2:** `git merge feature/login --no-ff` (Força a criação de um commit de merge, essencial no GitFlow).

### 12. `git rebase`
Reaplica os commits da sua branch atual no topo de outra branch, criando um histórico linear.
* **Exemplo 1:** `git rebase develop` (Rebasa a branch atual em cima da `develop`).
* **Exemplo 2:** `git rebase -i HEAD~3` (Inicia um rebase interativo dos últimos 3 commits).

## ��� Compartilhamento e Atualização

### 13. `git remote`
Gerencia os repositórios remotos rastreados.
* **Exemplo 1:** `git remote -v` (Lista os remotos com suas URLs).
* **Exemplo 2:** `git remote add origin https://url.com/repo.git` (Adiciona um novo remoto chamado `origin`).

### 14. `git push`
Envia os commits locais para o repositório remoto.
* **Exemplo 1:** `git push origin main` (Envia a branch `main` para o remoto `origin`).
* **Exemplo 2:** `git push --tags` (Envia todas as tags locais para o repositório remoto).

### 15. `git pull`
Busca as alterações do repositório remoto e já faz o merge na sua branch atual.
* **Exemplo 1:** `git pull origin develop` (Puxa e mescla as alterações da `develop` remota).
* **Exemplo 2:** `git pull --rebase` (Puxa as alterações e faz rebase em vez de merge).

### 16. `git fetch`
Baixa referências (commits, arquivos, tags) do repositório remoto, mas não faz o merge automático no seu código.
* **Exemplo 1:** `git fetch origin` (Busca todas as atualizações do remoto).
* **Exemplo 2:** `git fetch --prune` (Busca atualizações e remove branches locais que foram apagadas no remoto).

## ��� Inspeção e Versionamento

### 17. `git log`
Mostra o histórico de commits da branch.
* **Exemplo 1:** `git log` (Mostra o histórico detalhado).
* **Exemplo 2:** `git log --oneline --graph` (Mostra o histórico resumido com um gráfico visual das branches).

### 18. `git diff`
Mostra as diferenças de código entre commits, branches ou arquivos.
* **Exemplo 1:** `git diff` (Mostra alterações não "staged").
* **Exemplo 2:** `git diff main..develop` (Mostra a diferença entre a branch main e a develop).

### 19. `git tag`
Cria, lista ou deleta tags, muito usadas para marcar versões (Releases).
* **Exemplo 1:** `git tag` (Lista todas as tags existentes).
* **Exemplo 2:** `git tag -a v1.0.0 -m "Release 1.0.0"` (Cria uma tag anotada para a versão 1.0.0).

### 20. `git stash`
Armazena temporariamente mudanças não commitadas, limpando a área de trabalho para você trocar de branch.
* **Exemplo 1:** `git stash` (Guarda as alterações atuais).
* **Exemplo 2:** `git stash pop` (Aplica a última alteração guardada e a remove do stash).
