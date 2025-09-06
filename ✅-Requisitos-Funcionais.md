### ✅ RF01 – Cadastro
O sistema deve permitir que o usuário se cadastre com **nome completo**, **e-mail** e **senha**.

### ✅ RF02 – Login
O sistema deve permitir que o usuário com cadastro se **autentique com seu e-mail e senha**, garantindo acesso às funcionalidades do programa.

### ✅ RF03 – Cadastro de Locais de Interesse
O sistema deve permitir que **usuários autenticados** criem pontos de interesse com os seguintes campos obrigatórios:
- Nome
- Localização
- Categoria

O sistema deve **impedir a criação** se já existir local com o **mesmo nome num raio de 100 metros**.

### ✅ RF04 – Sistema de Avaliações
O sistema deve permitir que usuários autenticados:
- Criem **uma única avaliação por local**
- A avaliação deve conter:
  - **Nota obrigatória** de 0 a 5
  - **Comentário** com no mínimo **15 caracteres**

A nota exibida no local será a **média aritmética** de todas as avaliações.

### ✅ RF05 – Filtragem de Busca
Usando o sistema de categorização, o sistema deve permitir que o usuário autenticado realize buscas com **filtros baseados na atividade do local**, como:
- Restaurantes
- Mercados
- Outras categorias

### ✅ RF06 – Remoção de Locais Criados
O sistema deve permitir que **usuários autenticados deletem os pontos criados por eles mesmos**.

### ✅ RF07 – Sistema de Navegação
O sistema deve permitir uma **interatividade com o mapa**, exibindo os **locais cadastrados por todos os usuários autenticados**.

### ✅ RF08 – Recomendação de Locais por Proximidade
Durante a busca, o sistema deve **sugerir ao usuário autenticado** locais **próximos à sua localização**.

### ✅ RF09 – Cálculo do Raio de Distância
O sistema deve calcular, com base nas **coordenadas do usuário autenticado e do local**, a **distância entre eles**.

### ✅ RF10 – Solicitação de Permissão de Localização
O sistema deve:
- Solicitar **permissão explícita do usuário** para acessar sua localização geográfica
- **Apresentar informações claras** sobre como os dados de localização serão utilizados antes do uso de funcionalidades baseadas em proximidade

### ✅ RF11 – Perfil Institucional da Prefeitura
O sistema deve permitir que **representantes da prefeitura** criem um **perfil institucional diferenciado**, com permissões específicas para:
- Validar locais como oficiais

### ✅ RF12 – Validação de Pontos Turísticos Oficiais
O sistema deve permitir que representantes da prefeitura autenticados:
- Validem pontos de interesse cadastrados por usuários como:
  - **"Oficiais"**
  - **"Reconhecidos pela prefeitura"**
- Esses pontos devem exibir um **selo de verificação diferenciado** no mapa e na descrição do local

### ✅ RF13 – Moderação de Conteúdo pela Prefeitura
O sistema deve permitir que representantes da prefeitura autenticados em perfil institucional:
- **Atualizem informações** de pontos turísticos reconhecidos como oficiais

---