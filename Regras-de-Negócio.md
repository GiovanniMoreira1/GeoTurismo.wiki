## 📌 Regras de Negócio (RN)

### 📌 RN01 – Cadastro e Proprietário
O cadastro de um novo usuário (RF01) exige **um e-mail único e nome completo**.  
Após autenticação (RF02), o usuário se torna **"proprietário" dos pontos de interesse** que criar (RF03), sendo o único com permissão para excluí-los (RF06). A exclusão também **removerá permanentemente todas as avaliações associadas** ao local.

### 📌 RN02 – Avaliação Única e Qualificada
Cada usuário poderá **avaliar cada local apenas uma vez** (RF04), fornecendo obrigatoriamente:
- Uma **nota entre 0 e 5**
- Um **comentário com no mínimo 15 caracteres**

A nota exibida no local será a **média de todas as avaliações válidas**, calculada automaticamente.

### 📌 RN03 – Cadastro de Local com Validação
Para cadastrar um novo ponto de interesse (RF03), é obrigatório fornecer:
- Nome
- Localização
- Categoria

O sistema impedirá a criação se **já existir local com o mesmo nome a menos de 100 metros**, utilizando o cálculo de distância (RF09) para evitar duplicidades.

### 📌 RN04 – Privacidade da Localização e Recomendações
O sistema deve solicitar **permissão explícita** para acessar a localização do dispositivo (RF10).  
Se concedida:
- O sistema poderá sugerir locais num raio de **até 5 km** (RF08)
- Utilizará o **cálculo de distância (RF09)** para recomendações  
- **A localização exata do usuário em tempo real não será armazenada nem compartilhada**

### 📌 RN05 – Validação Institucional
Apenas representantes da prefeitura, autenticados com perfil institucional (RF11), poderão:
- **Validar pontos de interesse como "oficiais"** (RF12)
- **Atualizar informações de pontos validados** (RF13)

Pontos validados receberão:
- Um **selo visual diferenciado**
- **Maior destaque** no sistema de recomendações (RF08)  
Isso garante **credibilidade institucional** e promove o turismo oficial da região.