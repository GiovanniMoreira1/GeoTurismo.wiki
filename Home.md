# 🌍 Bem-vindo à nossa Wiki
## Turismo Autêntico e Personalizado  

O turismo moderno está em transformação. Cada vez mais, viajantes buscam **experiências autênticas**, que os conectem de verdade com a cultura local, fugindo dos roteiros turísticos padronizados e superexplorados.  

No entanto, ainda existe um desafio:  

- ❓ Como descobrir aqueles lugares únicos que só os **moradores locais** conhecem?  
- ❓ Onde encontrar **informações confiáveis e acessíveis** sobre pontos de interesse menos divulgados, mas culturalmente ricos?  

É para responder a essas questões que nasce o nosso projeto.  

---

## 🌟 Nossa Proposta  
Criar uma plataforma colaborativa que:  

- 🔎 Destaque **lugares escondidos** e experiências autênticas;  
- 🤝 Traga recomendações diretas de **moradores locais**;  
- 📌 Ofereça informações organizadas e acessíveis para viajantes que desejam explorar além do óbvio.  

---

## 🎯 Objetivo da Wiki  
Esta wiki foi criada para reunir informações sobre o projeto, desde a **ideia inicial** até as **etapas de desenvolvimento**. Aqui você encontrará:  

- 📄 Documentação do projeto;  
- ⚙️ Funcionalidades planejadas;  
- 📚 Pesquisas e referências;  
- 🛠️ Materiais produzidos pelo grupo.  

---

## ✅ Requisitos Funcionais

### RF01 – Cadastro
O sistema deve permitir que o usuário se cadastre com **nome completo**, **e-mail** e **senha**.

### RF02 – Login
O sistema deve permitir que o usuário com cadastro se **autentique com seu e-mail e senha**, garantindo acesso às funcionalidades do programa.

### RF03 – Cadastro de Locais de Interesse
O sistema deve permitir que **usuários autenticados** criem pontos de interesse com os seguintes campos obrigatórios:
- Nome
- Localização
- Categoria

O sistema deve **impedir a criação** se já existir local com o **mesmo nome num raio de 100 metros**.

### RF04 – Sistema de Avaliações
O sistema deve permitir que usuários autenticados:
- Criem **uma única avaliação por local**
- A avaliação deve conter:
  - **Nota obrigatória** de 0 a 5
  - **Comentário** com no mínimo **15 caracteres**

A nota exibida no local será a **média aritmética** de todas as avaliações.

### RF05 – Filtragem de Busca
Usando o sistema de categorização, o sistema deve permitir que o usuário autenticado realize buscas com **filtros baseados na atividade do local**, como:
- Restaurantes
- Mercados
- Outras categorias

### RF06 – Remoção de Locais Criados
O sistema deve permitir que **usuários autenticados deletem os pontos criados por eles mesmos**.

### RF07 – Sistema de Navegação
O sistema deve permitir uma **interatividade com o mapa**, exibindo os **locais cadastrados por todos os usuários autenticados**.

### RF08 – Recomendação de Locais por Proximidade
Durante a busca, o sistema deve **sugerir ao usuário autenticado** locais **próximos à sua localização**.

### RF09 – Cálculo do Raio de Distância
O sistema deve calcular, com base nas **coordenadas do usuário autenticado e do local**, a **distância entre eles**.

### RF10 – Solicitação de Permissão de Localização
O sistema deve:
- Solicitar **permissão explícita do usuário** para acessar sua localização geográfica
- **Apresentar informações claras** sobre como os dados de localização serão utilizados antes do uso de funcionalidades baseadas em proximidade

### RF11 – Perfil Institucional da Prefeitura
O sistema deve permitir que **representantes da prefeitura** criem um **perfil institucional diferenciado**, com permissões específicas para:
- Validar locais como oficiais

### RF12 – Validação de Pontos Turísticos Oficiais
O sistema deve permitir que representantes da prefeitura autenticados:
- Validem pontos de interesse cadastrados por usuários como:
  - **"Oficiais"**
  - **"Reconhecidos pela prefeitura"**
- Esses pontos devem exibir um **selo de verificação diferenciado** no mapa e na descrição do local

### RF13 – Moderação de Conteúdo pela Prefeitura
O sistema deve permitir que representantes da prefeitura autenticados em perfil institucional:
- **Atualizem informações** de pontos turísticos reconhecidos como oficiais

---


## 🔧 Requisitos Não Funcionais (RNF)

### RNF01 - Desempenho
O aplicativo deve carregar o mapa em tempo máximo de **5 (cinco) segundos**, em uma conexão de internet com velocidade mínima de **10 Mbps** e latência máxima de **100ms**.

### RNF02 - Segurança
Os dados sensíveis dos usuários autenticados deverão ser **guardados criptografados** no banco de dados do sistema.

### RNF03 - Disponibilidade
O sistema deve estar disponível para uso **99,5% do tempo**, excluindo janelas de manutenção programadas.

### RNF04 - Privacidade
O sistema **não deve compartilhar publicamente informações privadas dos usuários** (como e-mail ou localização exata em tempo real) sem consentimento explícito.

### RNF05 - Compatibilidade
O aplicativo móvel deve ser compatível com as **duas últimas versões dos sistemas operacionais Android e iOS**.

---

## 🧪 Requisitos Técnicos (RT)

### RT01 – Linguagem de Programação
O sistema usará **TypeScript** e **C#**.

### RT02 – Frameworks e Bibliotecas
O aplicativo móvel deve ser desenvolvido utilizando uma tecnologia multiplataforma: **React Native**, visando otimizar tempo e custo para Android e iOS.

### RT03 – Banco de Dados
O sistema deverá utilizar o **PostgreSQL** como banco de dados relacional.

### RT04 – Arquitetura
O sistema deve adotar arquitetura baseada em **microsserviços**.

### RT05 – Plataforma
O sistema deverá rodar em ambiente **Expo** (para React Native).

---

## 📌 Regras de Negócio (RN)

### RN01 – Cadastro e Proprietário
O cadastro de um novo usuário (RF01) exige **um e-mail único e nome completo**.  
Após autenticação (RF02), o usuário se torna **"proprietário" dos pontos de interesse** que criar (RF03), sendo o único com permissão para excluí-los (RF06). A exclusão também **removerá permanentemente todas as avaliações associadas** ao local.

### RN02 – Avaliação Única e Qualificada
Cada usuário poderá **avaliar cada local apenas uma vez** (RF04), fornecendo obrigatoriamente:
- Uma **nota entre 0 e 5**
- Um **comentário com no mínimo 15 caracteres**

A nota exibida no local será a **média de todas as avaliações válidas**, calculada automaticamente.

### RN03 – Cadastro de Local com Validação
Para cadastrar um novo ponto de interesse (RF03), é obrigatório fornecer:
- Nome
- Localização
- Categoria

O sistema impedirá a criação se **já existir local com o mesmo nome a menos de 100 metros**, utilizando o cálculo de distância (RF09) para evitar duplicidades.

### RN04 – Privacidade da Localização e Recomendações
O sistema deve solicitar **permissão explícita** para acessar a localização do dispositivo (RF10).  
Se concedida:
- O sistema poderá sugerir locais num raio de **até 5 km** (RF08)
- Utilizará o **cálculo de distância (RF09)** para recomendações  
- **A localização exata do usuário em tempo real não será armazenada nem compartilhada**

### RN05 – Validação Institucional
Apenas representantes da prefeitura, autenticados com perfil institucional (RF11), poderão:
- **Validar pontos de interesse como "oficiais"** (RF12)
- **Atualizar informações de pontos validados** (RF13)

Pontos validados receberão:
- Um **selo visual diferenciado**
- **Maior destaque** no sistema de recomendações (RF08)  
Isso garante **credibilidade institucional** e promove o turismo oficial da região.

---


✨ **Junte-se a nós nessa jornada de redescoberta do turismo, valorizando a autenticidade e a cultura local.**
