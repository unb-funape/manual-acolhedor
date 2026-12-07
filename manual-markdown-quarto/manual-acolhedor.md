---
format:
  html:
    minimal: true
    css: [_sanitize.css, _base.css]
    include-before-body: _before-body.html
    include-after-body: _after-body.html
---

<div class="title cover">

```{=html}
{{< include svg/cover.svg >}}
```

<div class="top"></div>

<div class="middle">

Manual do Sistema
Acolhedor
Complemento

</div>

<div class="bottom">

Dezembro de 2026

<div class="logo">

![logos](img/logos.png)

</div>

</div>

</div>

---

<div class="page-2col summary">

```{=html}
{{< include svg/summary.svg >}}
```

# Sumário

**[Login no sistema](#login-no-sistema)** [3]{.n}

- [Acesso com o Login de rede](#acesso-com-o-login-de-rede) [5]{.n}

- [Acesso com o Login gov.br](#acesso-com-o-login-govbr) [6]{.n}

**[Imigrante](#imigrante)** [8]{.n}

- [Lista de Imigrantes](#lista-de-imigrantes) [9]{.n}

- [Consultar Imigrante](#consultar-imigrante) [10]{.n}

- [Aba Registro do Imigrante](#aba-registro-do-imigrante) [12]{.n}

- [Aba Informações Adicionais](#aba-informações-adicionais) [18]{.n}

- [Aba Fotos](#aba-fotos) [34]{.n}

- [Aba Linha do Tempo](#aba-linha-do-tempo) [36]{.n}

**[Processos](#processos)** [37]{.n}

- [Aba Dados do Processo](#aba-dados-do-processo) [38]{.n}

- [Aba Participantes](#aba-participantes) [40]{.n}

- [Aba Observações](#aba-observações) [41]{.n}

- [Aba Histórico](#aba-histórico) [43]{.n}

- [Aba Pendências](#aba-pendências) [44]{.n}

- [Tramitação do processo](#tramitação-do-processo) [46]{.n}

- [Consultar Processo](#consultar-processo) [48]{.n}

- [Processos por grau de dificuldade de resolução](#processos-por-grau-de-dificuldade-de-resolução) [50]{.n}

**[Usuários do Sistema](#usuários-do-sistema)** [52]{.n}

- [Usuários e Grupos](#usuários-e-grupos) [53]{.n}

- [Cadastrar Usuário](#cadastrar-usuário) [54]{.n}

- [Editar Cadastro de Usuário](#editar-cadastro-de-usuário) [56]{.n}

- [Cadastre-se no Acolhedor](#cadastre-se-no-acolhedor) [57]{.n}

</div>

---

<div class="title">

```{=html}
{{< include svg/title.svg >}}
```

<div class="top"></div>

<div class="middle">

# Login no sistema {#login-no-sistema}

</div>

<div class="bottom"></div>

</div>

---

<div class="page-2col">

{{< include _header-login.md >}}

![](img/acolhedor_01.png)

O *login* do sistema é realizado por meio do login de rede do MDS ou das contas ouro ou prata do sistema gov.br na url [https://acolhedor.mds.redes.unb.br/](https://acolhedor.mds.redes.unb.br/)

Ao acionar a opção Entrar com o gov.br ou MDS, o sistema apresenta a tela de login.

![](img/acolhedor_02.png)

</div>

---

<div class="page-2col">

{{< include _header-login.md >}}

## Acesso com o Login de rede {#acesso-com-o-login-de-rede}

O login de rede é concedido aos colaboradores internos do Ministério do Desenvolvimento e Assistência Social, Família e Combate à Fome.

Informe o <kbd>1</kbd> usuário de rede, <kbd>2</kbd> senha e acione a opção <kbd>3</kbd> Entrar com usuário de rede MDS.

Ao <kbd>5</kbd> autorizar o uso dos dados pessoais, o sistema apresenta a <kbd>6</kbd> tela inicial do Sistema Acolhedor.

![](img/acolhedor_03.png)

Do lado esquerdo da tela, você pode visualizar o <kbd>7</kbd> menu e submenu(s) compatíveis com o <kbd>8</kbd> perfil atribuído.

</div>

---

<div class="page-2col">

{{< include _header-login.md >}}

## Acesso com o Login gov.br {#acesso-com-o-login-govbr}

A conta é gratuita e permite a identificação do usuário para acessar serviços digitais do governo federal.

![](img/acolhedor_04.png)

<kbd>2</kbd> Após informar o acesso por meio da conta gov.br, na tela do <kbd>3</kbd> *login* gov.br, informe o número do CPF (número pessoal e único de 11 dígitos), senha e acione a opção <kbd>4</kbd> Continuar.

**Validação em duas etapas:** Se ativada, insira o código enviado por e-mail ou SMS.

O sistema apresenta a tela Autorização de uso de dados pessoais:

*(Permanece a tela de autorização de uso de dados pessoais apresentada anteriormente.)*

Ao <kbd>5</kbd> autorizar o uso dos dados pessoais, o sistema apresenta a <kbd>6</kbd> tela inicial do Sistema Acolhedor.

</div>

---

<div class="page-2col">

{{< include _header-login.md >}}

![](img/acolhedor_05.png)

Do lado esquerdo da tela, você pode visualizar o <kbd>7</kbd> menu e submenu(s) compatíveis com o <kbd>8</kbd> perfil atribuído.

</div>

---

<div class="title">

```{=html}
{{< include svg/title.svg >}}
```

<div class="top"></div>

<div class="middle">

# Imigrante {#imigrante}

</div>

<div class="bottom"></div>

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

## Lista de Imigrantes {#lista-de-imigrantes}

Para **consultar o cadastro do Imigrante**, acione o menu Imigrante e o submenu Lista ou as opções Início e Listar no menu suspenso do lado direito.

![](img/acolhedor_06.png)

A lista de Imigrantes Cadastrados apresenta as informações:

- **Registro** – coluna que informa o número de cadastro do imigrante gerado automaticamente pelo sistema;

- **CPF** – coluna que informa o número do CPF do imigrante (se disponível);

- **Status da documentação** - coluna que informa o status da documentação do imigrante;

- **Nome** – coluna que informa o nome completo do imigrante;

- **Data de nascimento** – coluna que informa a data de nascimento do imigrante;

- **Estado civil** – coluna que informa o estado civil informado no cadastro;

- **Sexo** – coluna que informa o sexo do imigrante;

- **Etnia** – coluna que informa o grupo étnico ao qual o imigrante pertence;

- **Situação de abrigamento** – coluna que informa a condição atual de moradia ou abrigo do imigrante;

- **Atualização** –– coluna que informa a data da última atualização do cadastro;

- **Ações** – coluna que apresenta as opções:
  - **Abrir** - opção que, ao ser acionada, apresenta o cadastro do imigrante para edição.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

## Consultar Imigrante {#consultar-imigrante}

Para **refinar a lista de resultados**, clique na opção Busca no menu suspenso. O sistema abrirá os filtros de pesquisa, permitindo uma busca mais direcionada.

![](img/acolhedor_07.png)

Preencha os campos conforme as informações que deseja consultar:

- **CPF –** campo para filtrar por número de CPF;

- **Nome –** campo para filtrar por nome completo ou parcial;

- **Naturalidade –** campo para filtrar por país ou cidade de origem;

- **Idade inicial / final –** campo para filtrar por faixa etária;

- **Estado civil –** campo para filtrar por estado civil;

- **Sexo –** campo para filtrar pelo sexo do imigrante;

- **Escolaridade –** campo para filtrar por nível de instrução. As opções são:
  - Feminino;
  - Masculino.

- **Profissão –** campo para filtrar por ocupação;

- **Necessidade especial –** campo para filtrar por imigrante com deficiência ou necessidades específicas;

- **Documentado / Indocumentado –** campo para filtrar por situação documental. As situações são:
  - Documentado;
  - Indocumentado.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

- **Situação de abrigamento / moradia –** campo para filtrar por situação da moradia ou abrigo. As situações são:
  - Não interiorizado;
  - Não informado;
  - Abrigado;
  - Alojado;
  - Casa alugada;
  - Imigrante não localizado;
  - Interiorizado;
  - Local cedido;
  - Não abrigado;
  - Ocupação espontânea;
  - Sem informação.

- **Abrigo –** campo para filtrar por tipo de moradia ou abrigo. As opções são apresentadas de acordo com a situação informada;

- **Benefício recebido –** campo para filtrar por imigrante que recebe benefícios sociais;

- **Gestante –** campo para filtrar por imigrante gestante. As opções são:
  - Sim;
  - Não;
  - Não declarado.

- **Lactante –** campo para filtrar por imigrante lactante. As opções são:
  - Sim;
  - Não;
  - Não declarado.

- **Menor desacompanhado –** campo para filtrar por menor desacompanhado. As opções são:
  - Sim;
  - Não;
  - Não declarado.

- **Indígena / Não indígena –** campo para filtrar por imigrante indígena;

- **Situação familiar (caso menor) –** campo para filtrar por situação familiar de menores de idade. As opções são:
  - Criança ou adolescente desacompanhada;
  - Criança ou adolescente separado;
  - Criança com representante legal;
  - Não informada.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

- **Cancelar** – opção que, ao ser acionada, realiza a busca do(s) cadastro(s) do(s) imigrante(s), de acordo com o(s) parâmetro(s) informado(s).

- **Limpar** – opção que, ao ser acionada, limpa as informações preenchidas e permanece na mesma tela.

Quanto mais específicos forem os filtros aplicados, mais precisos e rápidos serão os resultados exibidos na consulta.

## Aba Registro do Imigrante {#aba-registro-do-imigrante}

Para **cadastrar o imigrante**, acione o menu Imigrante e o submenu Cadastrar ou a opção Novo no menu suspenso do lado direito.

A tela **Cadastrar Imigrante** apresenta abas com campos agrupados em e seções para facilitar o preenchimento das informações.

![](img/acolhedor_08.png)

### Registro do Imigrante

### Dados Iniciais

- **CPF** – campo para informar o CPF do imigrante;

- **Nome** – campo para informar o nome do imigrante; *(campo obrigatório)*

- **Sobrenome** – campo para informar o sobrenome do imigrante; *(campo obrigatório)*

- **Data de nascimento** – campo para informar a data de nascimento do imigrante; *(campo obrigatório)*

- **Estado civil** – campo para informar o estado civil do imigrante;

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

- **Cédula (país de origem)** – campo para informar o número do documento de identificação emitido no país de origem;

- **Sexo** – campo para informar o sexo do imigrante; *(campo obrigatório)*
  - Masculino;
  - Feminino.

- **Identidade de gênero** – campo para informar a identidade de gênero do imigrante; (se aplicável)
  - Sem informação;
  - Cisgênero;
  - Transgênero;
  - Não-Binário.

- **Nome da mãe** – campo para informar o nome completo da mãe do imigrante; *(campo obrigatório)*

- **Naturalidade** – campo para informar o país de nascimento do imigrante; *(campo obrigatório)*

- **Etnia** – campo para informar a etnia do imigrante; (*campo obrigatório)*

- **Situação de abrigamento** – campo para informar a situação do abrigamento do imigrante; *(campo obrigatório)*

- **Abrigo / Situação** – campo para informar o tipo de abrigo; *(campo obrigatório)*

- **Data de entrada no abrigo** – campo para informar a data em que o imigrante foi acolhido;

- **Endereço adicional** – campo para informar o endereço de residencial atual do imigrante;

- **Local de registro** – campo para informar o local de preenchimento do cadastro.

![](img/acolhedor_09.png)

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_10.png)

### Dados Complementares

- **Tipo de membro familiar** – campo para informar o grau de parentesco com o ponto focal da família;

- **Ponto focal** – campo para informar o nome do responsável ou representante da família;

- **Nº CadÚnico** – campo para informar o número do Cadastro Único do imigrante, se houver;

- **Condição no Brasil** – campo para informar a situação migratória (refúgio, residência temporária, etc.) do imigrante;

- **Documento migratório** – campo para informar o tipo de documento apresentado pelo imigrante;

- **Número do documento migratório** – campo para informar o número do documento migratório do imigrante;

- **Validade do documento migratório** – campo para informar a data de validade do documento migratório do imigrante;

- **Telefone principal** – campo para informar o número de telefone principal para contato;

- **Telefone secundário** – campo para informar o número de telefone alternativo;

- **E-mail** – campo para informar o endereço de e-mail do imigrante.

### Grupo Familiar

Nessa seção, podem ser incluídas as informações dos familiares vinculados ao imigrante cadastrado, permitindo acompanhar a composição familiar e vínculos de parentesco.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_11.png)

### Outras Informações

- **País de origem (último local de passagem)** – campo para informar o país de origem do imigrante;

- **Cidade de origem (última cidade de passagem)** – campo para informar a cidade de origem do imigrante;

- **Data de chegada ao Brasil** – campo para informar a data de entrada no Brasil;

- **Província de origem** – campo para informar a província ou estado de origem do imigrante;

- **Possui CNH** – campo para informar se o imigrante possui carteira de motorista;
  - Não declarado;
  - Sim;
  - Não.

- **Possui Carteira de Trabalho (CTPS)** – campo para informar se o imigrante possui carteira de trabalho;
  - Não declarado;
  - Sim;
  - Não.

- **Nº de Registro do SUS** – campo para informar o número do cartão de saúde;

- **Raça** – campo para informar a raça do imigrante. As opções são:
  - Branca;
  - Preta;
  - Parda;
  - Amarela;
  - Indígena.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

- **Renda familiar** – campo para informar a renda total da família do imigrante;

- **Grávida** – campo para informar se a imigrante está gravida. As opções são:
  - Não declarado;
  - Sim;
  - Não.

- **Lactante** – campo para informar se a imigrante está em período de amamentação;
  - Não declarado;
  - Sim;
  - Não.

- **Matriculado em escola (se menor)** – campo para informar se o imigrante menor de idade está matriculado na escola;

- **Situação familiar** – campo para informar a situação familiar do imigrante;
  - Não informar;
  - Criança ou adolescente separado;
  - Criança ou adolescente desacompanhado;
  - Criança com representante legal.

- **Comprovação documental de parentesco** – campo para informar a comprovação do documento de vínculo familiar com o ponto focal.
  - Não informado;
  - Sim;
  - Não.

![](img/acolhedor_12.png)

### Escolaridade

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

- **Escolaridade** – campo para informar o grau de escolaridade do imigrante;

- **Curso** – campo para informar o curso realizado pelo imigrante;

- **Instituição** - campo para informar a instituição de ensino;

- **Ano conclusão** - campo para informar o ano de conclusão;

![](img/acolhedor_13.png)

### Consentimento

Termo de consentimento para aceite do imigrante.

### Ações Disponíveis

- **Salvar** – opção que, ao ser acionada, valida as informações preenchidas e **salva o cadastro**.

- **Cancelar** – opção que, ao ser acionada, cancela a ação e permanece na mesma tela.

**Atualizado por** - campo que informo o responsável pelo cadastro ou atualização do cadastro.

**Última atualização** - campo que informa a data do cadastro ou a data da última atualização.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

## Aba Informações Adicionais {#aba-informações-adicionais}

### Profissão

Na aba **Informações adicionais**, acesse o bloco **Profissão** para visualizar e gerenciar as profissões vinculadas ao imigrante.

![](img/acolhedor_14.png)

O bloco apresenta uma lista com as experiências profissionais cadastradas, contendo:

- **Profissão** – coluna que informa a profissão ou experiência do imigrante.

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar profissão

Para **adicionar** uma nova profissão ou experiência ao cadastro do imigrante, acione a opção **Cadastrar Profissões.**

Na modal **Formulário**, será exibido o campo:

- **Profissão** – campo para informar a profissão ou experiência do imigrante.

- **Enviar** – opção que ao ser acionada, válida as informações preenchidas e conclui o cadastro.

- **Fechar** – opção que ao ser acionada, fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

*“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”*

Com as opções disponíveis:

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

### Necessidades Especiais

Na aba **Informações adicionais**, acesse o bloco **Necessidades Especiais** para visualizar e gerenciar as profissões vinculadas ao imigrante.

![](img/acolhedor_15.png)

O bloco apresenta uma lista com as experiências profissionais cadastradas, contendo:

- **Necessidade** – informa a profissão ou experiência do imigrante.

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar Necessidade Especial

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

Para **adicionar** uma nova necessidade especial ao cadastro do imigrante, acione a opção **Cadastrar Necessidade Especial.**

![](img/acolhedor_16.png)

A modal **Cadastro de Necessidade Especial**, será exibido o campo:

- **Necessidade Especial** – informe a necessidade especial do imigrante.

- **Enviar** – opção que ao ser acionada, válida as informações preenchidas e conclui o cadastro.

- **Fechar** – opção que ao ser acionada, fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

*“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”*

Com as opções disponíveis:

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

### Escolaridade

Na aba **Informações adicionais**, acesse o bloco **Escolaridade** para visualizar e gerenciar a escolaridade ou curso vinculado ao imigrante.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_17.png)

O bloco apresenta uma lista com a(s) escolaridade(s) cadastrada(s), contendo:

- **Nível** – informa o nível de escolaridade ou curso do imigrante;

- **Curso** – informa a escolaridade ou curso;

- **Instituição** – informa o nome da instituição de ensino;

- **Conclusão** – informa o ano de conclusão da escolaridade ou curso;

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar Escolaridade

Para **adicionar** uma nova escolaridade ao cadastro do imigrante, acione a opção **Cadastrar Escolaridade.**

![](img/acolhedor_18.png)

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

Na modal **Formulário**, será exibido o campo:

- **Escolaridade** – informe a escolaridade;

- **Curso** – informe o curso;

- **Instituição** – informe o nome da instituição de ensino;

- **Ano conclusão** – informe o ano de conclusão.

Ao final do preenchimento, utilize uma das opções abaixo:

- **Enviar** – opção que ao ser acionada, válida as informações preenchidas e conclui o cadastro.

- **Fechar** – opção que ao ser acionada, fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

*“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”*

Com as opções disponíveis:

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

### Vacinas

Na aba **Informações adicionais**, acesse o bloco **Vacinas** para visualizar e gerenciar a(s) vacinas registradas para o imigrante.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_19.png)

O bloco apresenta uma lista com a(s) escolaridade(s) cadastrada(s), contendo:

- **Vacina** – informa a vacina recebida pelo imigrante;

- **Lote** – informa o lote da vacina;

- **Ministrada em** – informa a data em que a vacina foi recebida;

- **Dose** – informa a dose recebida;

- **Local** – informa o local em que a vacina foi ministrada;

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar Vacina

Para **adicionar** uma nova vacina ao cadastro do imigrante, acione a opção **Cadastrar Vacinas.**

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_20.png)

Na modal **Vacina**, será exibido os campos:

- **Vacina** – informe a escolaridade;

- **Lote** – informe o curso;

- **Dose** – informe a dose recebida;

- **Data ministrada** – informe a data em que a dose foi ministrada;

- **Local** – informe o local onde a vacina foi realizada.

- **Enviar** – opção que ao ser acionada, válida as informações preenchidas e conclui o cadastro.

- **Fechar** – opção que ao ser acionada, fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

*“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”*

Com as opções disponíveis:

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

### Qualificação

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

Na aba **Informações adicionais**, acesse o bloco **Qualificação** para visualizar e gerenciar a (s) qualificação(ões) registrada(s) para o imigrante.

![](img/acolhedor_21.png)

O bloco apresenta uma lista com a(s) qualificação(ões) cadastrada(s), contendo:

- **Qualificação** – informa a escolaridade ou curso do imigrante;

- **Instituição** – informa a escolaridade ou curso do imigrante;

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar Qualificação

Para **adicionar** uma nova qualificação ao cadastro do imigrante, acione a opção **Cadastrar Qualificação.**

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_22.png)

Na modal **Formulário**, será exibido o campo:

- **Curso** – informe o curso/ qualificação;

- **Instituição** – informe o nome da instituição de ensino;

- **Enviar** – opção que ao ser acionada, válida as informações preenchidas e conclui o cadastro.

- **Fechar** – opção que ao ser acionada, fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

*“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”*

As opções disponíveis são:

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

### Experiência Profissional

Na aba **Informações adicionais**, acesse o bloco **Experiência Profissional** para visualizar e gerenciar a(s) experiência(s) profissional(is) registrada(s) para o imigrante.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_23.png)

O bloco apresenta uma lista com a(s) experiência(s) cadastrada(s), contendo:

- **Profissão** – informa a profissão/ experiência do imigrante;

- **Período** – informa o período da atividade;

- **Local** – informa o nome do estabelecimento em que a atividade foi realizada;

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar Experiência

Para **adicionar** uma nova profissão/ experiencia ao cadastro do imigrante, acione a opção **Cadastrar Experiência Profissional.**

![](img/acolhedor_24.png)

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

Na modal **Formulário**, será exibido o campo:

- **Profissão desempenhada** – informe a atividade desempenhada;

- **Período** – informe o período em que a atividade foi desempenhada;

- **Local que trabalhou** – informe o nome do estabelecimento em que a atividade foi desempenhada.

- **Enviar** – opção que ao ser acionada, válida as informações preenchidas e conclui o cadastro.

- **Fechar** – opção que ao ser acionada, fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

*“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”*

As opções disponíveis são:

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

### Observações

Na aba **Informações adicionais**, acesse o bloco **Observações** para visualizar e gerenciar as observações registradas para o imigrante.

![](img/acolhedor_25.png)

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

O bloco apresenta uma lista com as observações cadastradas, contendo:

- **Data** – informa a data do registro da observação no cadastro do imigrante;

- **Responsável** – informa o responsável pelo registro da observação;

- **Observação** – informa a observação;

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar Observações

Para **adicionar** uma nova observação ao cadastro do imigrante, acione a opção **Cadastrar Observações.**

![](img/acolhedor_26.png)

Na modal **Observações**, será exibido o campo:

- **Observação** – informe a observação a ser registrada no cadastro do imigrante.

- **Enviar –** opção que ao ser acionada, válida as informações preenchidas e conclui o cadastro.

- **Fechar** – opção que ao ser acionada, fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

**Com as opções disponíveis:**

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

### Alterações

Na aba **Informações adicionais**, acesse o bloco **Alterações** para visualizar e gerenciar as observações registradas para o imigrante.

![](img/acolhedor_27.png)

O bloco apresenta uma lista com as alterações cadastradas, contendo:

- **Tipo** – informa o tipo de alteração registrada;

- **Status** – informa o status da alteração;

- **Obs.** – informa a observação registrada para o tipo de alteração;

- **Data** – informa a data em que a alteração foi registrada;

- **Doc.** – informa o documento vinculado ao registro, com possibilidade de download;

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar Alterações

Para **adicionar** uma nova escolaridade ao cadastro do imigrante, acione a opção **Cadastrar Alterações.**

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_28.png)

Na modal **Formulário**, será exibido o campo:

- **Tipo Alteração** – informe o tipo de alteração;

- **Observação** – informe a observação referente a alteração;

- **Status** – informe o status da alteração;

- **Documento** – informe o documento referente a alteração.

Ao final do preenchimento, utilize uma das opções abaixo:

- **Enviar** – válida a informação preenchida e conclui o cadastro da alteração.

- **Fechar** – fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”

**Com as opções disponíveis:**

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

### Benefício Social

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

Na aba **Informações adicionais**, acesse o bloco **Benefício Social** para visualizar e gerenciar os benefícios sociais registrados para o imigrante.

![](img/acolhedor_29.png)

O bloco apresenta uma lista com os benefícios sociais cadastrados, contendo:

- **Benefício** – informa o benefício social registrado;

- **Data registro** – informa a data do registro;

- **Ações** – coluna que apresenta as opções:
  - **Exclusão** - opção que, ao ser acionada, exclui o registro da lista.

### Cadastrar Observação

Para **adicionar** uma nova escolaridade ao cadastro do imigrante, acione a opção **Cadastrar Benefícios.**

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_30.png)

Na modal **Formulário**, será exibido o campo:

- **Benefício Social** – informe o benefício social a ser registrada.

Ao final do preenchimento, utilize uma das opções abaixo:

- **Enviar** – válida a informação preenchida e conclui o cadastro do benefício social.

- **Fechar** – fecha a modal sem salvar as informações inseridas, retornando o foco para à lista.

### Excluir registro

Para **excluir** um registro listado, acesse a opção **Excluir**, disponível na coluna **Ações**.

O sistema exibirá a mensagem:

*“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”*

As opções disponíveis são:

- **OK** – opção que ao ser acionada, confirma a exclusão do registro;

- **Cancelar** – opção que ao ser acionada, cancela a operação e mantém o registro cadastrado.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

## Aba Fotos {#aba-fotos}

Na aba **Fotos**, visualize e gerencie a foto do imigrante.

![](img/acolhedor_31.png)

A tela apresenta a foto do imigrante com as opções:

- **Ver** – opção para visualizar a imagem/ foto;

- **Excluir** – opção para excluir a imagem/ foto vinculada ao cadastro do imigrante;

- **Cadastrar fotos** – opção para incluir ou substituir a imagem/ foto vinculada ao cadastro do imigrante.

### Cadastrar fotos

Para **adicionar** uma nova foto ao cadastro do imigrante, acione a opção **Cadastrar Fotos.**

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

![](img/acolhedor_32.png)

Na modal **Formulário**, será exibido o campo:

- **Capturar** – após posicionamento adequado da pessoa, acione a opção **Capturar**.

Após a captura da imagem, utilize uma das opções abaixo:

- **Salvar** – válida a imagem e registra da foto no cadastro do imigrante;

- **Fechar** – fecha a modal sem salvar a foto, retornando o foco para à aba.

### Excluir foto

Para **excluir** a foto do imigrante, clique no botão **Excluir**, o sistema exibirá a mensagem:

*“Confirma a exclusão do registro? Essa operação não poderá ser desfeita.”*

As opções disponíveis são:

- **OK** – confirma a exclusão da foto;

- **Cancelar** – cancela a operação e mantém a foto cadastrada.

</div>

---

<div class="page-2col">

{{< include _header-imigrante.md >}}

## Aba Linha do Tempo {#aba-linha-do-tempo}

Na aba **Linha do Tempo**, são exibidos, em ordem cronológica, todos os registros e intervenções realizados para o imigrante, incluindo alterações cadastrais e a evolução do processo de interiorização.

![](img/acolhedor_33.png)

</div>

---

<div class="title">

```{=html}
{{< include svg/title.svg >}}
```

<div class="top"></div>

<div class="middle">

# Processos {#processos}

</div>

<div class="bottom"></div>

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

## Aba Dados do Processo {#aba-dados-do-processo}

Para **cadastrar o processo de interiorização**, acione o menu Processos e o submenu Cadastrar. O sistema apresenta o formulário dividido em abas com campos agrupados em seções para facilitar o preenchimento das informações.

![](img/acolhedor_34.png)

*Figura 1 – Tela inicial de cadastro do processo de interiorização.*

A aba Dados do Processo reúne as informações gerais da interiorização, incluindo a modalidade do processo, o receptor, a entidade responsável, a origem, o destino e a prioridade de atendimento.

A tela **Cadastrar Processo** apresenta o formulário dividido por com os campos:

- **Classificação -** campo que informa a classificação atribuída pelo sistema, conforme critérios internos. O operador não deve preencher este campo manualmente.

- **Receptor -** campo para informar o receptor do imigrante (pessoa, família, instituição ou ponto de acolhimento) no destino vinculado ao processo. Caso o receptor ainda não esteja cadastrado, utilize a opção Cadastrar novo receptor.

- **Tipo de processo -** campo para informar a modalidade da interiorização. Podem ser apresentadas as opçõe:
  - Institucional (Inst);
  - Reunião Social (RS);
  - Reunificação Familiar (RF);
  - Sociedade Civil (SC1);
  - Vaga de Emprego Sinalizado (VES).

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

- **Vaga (VES) -** campo para detalhar a vaga quando a modalidade envolver emprego sinalizado.

- **Entidade -** campo para informa o órgão, agência ou a organização responsável /associada ao processo (como ACNUR, ADRA, OIM, COTER, FT Log Hum RR, Ministério da Cidadania e entidades religiosas ou sociais).

### Origem e destino

- **Cidade destino -** campo para informar o município e a unidade federativa para onde o imigrante será interiorizado.

- **Origem do processo -** campo para informar a localidade de origem administrativa do processo. Opções possíveis:
  - Assis Brasil – AC;
  - Boa Vista – RR;
  - Manaus – AM;
  - Pacaraima – RR;
  - Rio Branco – AC.

- **Local de embarque -** campo para informar o ponto de partida da viagem. A origem administrativa e o local físico de embarque podem coincidir ou ser diferentes.

- **Abrigo de origem -** campo para informar o abrigo em que o imigrante está acolhido antes da interiorização.

- **Prioridade -** campo para informar se o processo deve receber tratamento prioritário.

- **Salvar rascunho** - opção que, ao ser acionada, salva os registros informados. O processo ficará disponível na lista para continuidade e, quando reaberto, apresentará os dados já preenchidos para edição.

- **Fechar** - opção que, ao ser acionada, cancela a ação e fecha a janela.

Para iniciar formalmente a tramitação, selecione INICIADO. O sistema poderá solicitar o preenchimento ou a confirmação do teto, que representa um limite orçamentário, de vagas ou de capacidade operacional aplicado ao processo.

> **Atenção:** Depois de informar o teto e confirmar a operação, o status poderá mudar de Rascunho para Iniciado, permitindo o encaminhamento para as etapas de revisão.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

## Aba Participantes {#aba-participantes}

Na aba **Participantes**, é realizado o vínculo dos imigrantes beneficiários ao processo de interiorização, bem como o envio dos documentos necessários.

![](img/acolhedor_35.png)

*Figura 2 – Aba Participantes do processo.*

Para vincular o imigrante ao processo de interiorização, acione a opção Incluir Imigrante. O sistema apresenta a janela para realizar a pesquisa do imigrante por meio do CPF, nome ou número de registro.

Os imigrantes vinculados ao processo serão listados por:

- **Número sequencial** - coluna que informa a sequência de vínculo ao processo.

- **Participante -** coluna que informa o documento e nome completo do imigrante.

- **Relação familiar** - coluna que informa a posição ocupada pelo imigrante no grupo familiar (receptor, cônjuge ou filho).

- **Ações - coluna que apresenta os ícones de ações possíveis.**
  - **Enviar documentos** - opção que, ao ser acionada, possibilita o upload do documento a ser anexado ao processo de interiorização.

### Upload do documento

Para **anexar um documento ao processo de internalização**, acione a opção **Enviar documentos** na coluna ações.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

![](img/acolhedor_36.png)

Na janela exibida (modal), confira o nome do participante e selecione o tipo de documento correspondente. Selecione o arquivo desejado em seu dispositivo. O arquivo deve atender ao requisitos:

- **Formatos aceitos:** JPEG, JPG, PNG ou PDF.

- **Tamanho máximo:** 5 MB.

## Aba Observações {#aba-observações}

Para **consultar as observações** cadastras para o processo, acione a aba **Observação**.

![](img/acolhedor_37.png)

**Lista composta pelas colunas:**

- **Número sequencial** - coluna que apresenta a sequência de cadastro do registro.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

- **Observação** - coluna que apresenta a observação.

- **Autor** - coluna que informa o nome do responsável pelo registro.

- **Data** - coluna que informa a data e hora em que a observação foi inserida no processo.

### Cadastrar Observação

Para **adicionar uma observação** ao processo, acione a opção **Incluir observação,** o sistema apresenta a janela (modal) formulário.

![](img/acolhedor_38.png)

*Figura 4 – Formulário de inclusão de observação.*

A janela **Formulário**, contém os seguintes dados:

- Texto da Observação - campo para registrar a observação;

- Enviar – opção que, ao ser acionada, salva o registro e atualiza a lista.

- Fechar – opção que, ao ser acionada, cancela a ação e fecha a janela.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

## Aba Histórico {#aba-histórico}

A aba Histórico **apresenta o registro cronológico das ações** realizadas no processo e funciona como instrumento de acompanhamento da tramitação.

![](img/acolhedor_39.png)

*Figura 5 – Registro do histórico do processo.*

- **Data –** coluna que apresenta a data e hora da ação no formato DD/MM/AAAA HH:MM:SS.

- **Status -** coluna que apresenta a situação do processo no momento da ação.

- **Observação -** coluna que apresenta a descrição automática da ação realizada.

- **Responsável -** coluna que apresenta o nome do usuário que executou a operação.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

## Aba Pendências {#aba-pendências}

Para **consultar as pendências** cadastras para o processo, acione a aba **Pendência**.

**Lista composta pelas colunas:**

- **Número sequencial** - coluna que apresenta a sequência de cadastro do registro.

- **Observação** - coluna que apresenta a observação.

- **Autor** - coluna que informa o nome do responsável pelo registro.

- **Data** - coluna que informa a data e hora em que a observação foi inserida no processo.

Para incluir uma pendência, selecione o botão verde INCLUIR PENDÊNCIA e descreva a questão apresentada. A tabela exibirá a descrição da pendência, o status atual e as ações disponíveis.

Na coluna Ações, selecione RESOLVER para marcar a pendência como solucionada ou para atualizar a sua situação.

### Cadastrar Pendência

Para **adicionar uma pendência** ao processo, acione a opção **Incluir Pendência,** o sistema apresenta a janela (modal) formulário.

![](img/acolhedor_40.png)

*Figura 6 – Formulário de inclusão de pendência.*

A janela **Formulário**, contém os seguintes dados:

- Descreva a Pendência - campo para registrar a pendência;

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

- Enviar – opção que, ao ser acionada, salva o registro e atualiza a lista.

- Fechar – opção que, ao ser acionada, cancela a ação e fecha a janela.

Antes de encaminhar o processo para as próximas etapas, verifique se os critérios documentais mínimos foram atendidos.

Para o **beneficiário**, devem ser apresentados pelo menos 2 dos 3 documentos a seguir:

- Documento de identificação ou de regularização migratória - Carteira de Registro Nacional Migratório, Protocolo de Solicitação de Refúgio ou Protocolo de Requerimento de Residência.

- CPF.

- Cartão de vacinação, incluindo Tríplice Viral e Febre Amarela.

Para o **receptor**, devem ser apresentados pelo menos 3 dos 4 documentos exigidos pelo sistema, considerando a documentação aplicável ao caso:

- Documento de identificação. Para brasileiro, RG, CNH ou carteira profissional. Para estrangeiro, Carteira de Registro Nacional Migratório, Protocolo de Refúgio ou Protocolo de Residência.

- Termo de Compromisso, também identificado como Declaración de Consentimiento y Responsabilidad.

- Comprovante de residência, como fatura, contrato de aluguel ou declaração de residência.

> **Importante:** Somente depois de cumprir os critérios documentais mínimos o processo poderá ser encaminhado para as próximas etapas de tramitação.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

## Tramitação do processo {#tramitação-do-processo}

Depois da inicialização correta, a tela Dados do Processo exibirá a mensagem “Registro criado com sucesso!”. O cabeçalho passará a mostrar o número do processo e o status Iniciado.

![](img/acolhedor_41.png)

*Figura 7 – Tela do processo com as ações de tramitação.*

A tela Processo apresenta as ações:

- Arquivar - O botão ARQUIVAR encerra um processo que não seguirá adiante, por motivo de desistência, reprovação, perda de interesse ou outra razão administrativa. O processo deixará de tramitar, permanecerá disponível para consulta histórica e não poderá continuar no fluxo de interiorização.

- Rev. Documental - opção encaminha o processo para a equipe responsável pela conferência dos documentos anexados dos beneficiários e do receptor. O sistema apresenta mensagem de confirmação, com as opções Confirmar e Cancelar.

- Retornar - opção que retorna o processo para correções, complementação de documentos, ajuste de informações ou solução de pendências. Ao acionar a opção, o sistema apresenta a janela observação, para registro do motivo da devolução

- Rev. Agência - opção que encaminha o processo para a análise da entidade ou do organismo responsável pela interiorização.

- Rev. Final (FT) - opção que encaminha o processo para a revisão final pela Força-Tarefa (FT).

- **Apoio Social** - opção que encaminha o processo para a etapa de apoio social, quando houver necessidade de avaliação ou providên

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

- Ag. FFT - opção que encaminha o processo para a etapa de análise ou acompanhamento pela estrutura responsável da Força-Tarefa. Utilize essa opção somente quando o processo estiver na fase correspondente do fluxo e após conferir os dados e documentos.

- Encerrar - opção que finaliza o processo de interiorização depois do preenchimento das informações necessárias, incluindo os dados de embarque. Para concluir a operação, é obrigatório informar a Data Interiorização (Viagem). Essa data deve ser preenchida no formato aceito pelo sistema. Enquanto o campo estiver vazio ou inválido, será exibida uma mensagem de erro e o processo não poderá ser encerrado. Depois de encerrado, o processo não permitirá novas alterações nos campos principais. O sistema manterá os dados consolidados e o histórico para consulta.

- Cancelar interiorização - opção que cancela a interiorização e registra que a viagem ou o processo de interiorização do grupo não será realizado. O sistema apresentar a janela para justificativa do cancelamento.

- Salvar – opção que salva as informações preenchidas ou alteradas e mantém o status atual do processo.

Quando o status aparece como Interiorizado na lista de Processos de Interiorização, significa que as etapas obrigatórias foram concluídas e que o processo foi finalizado no sistema Acolhedor. O registro permanecerá disponível para consulta e controle histórico.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

## Consultar Processo {#consultar-processo}

Para **consultar o processo**, acione o menu **Processos** e o submenu **Pesquisar**. A tela apresenta campos de filtro que permitem localizar um ou mais registros de acordo com os critérios informados.

![](img/acolhedor_42.png)

*Figura 9 – Tela de consulta e pesquisa de processos.*

Preencha os campos conforme as informações que deseja consultar:

- **Nº do processo -** campo para informar o número do processo desejado.

- **Nome do beneficiário -** campo para informar a nome do beneficiário/ imigrante vinculado.

- **CPF do beneficiário -** campo para informar o CPF do beneficiário/ imigrante.

- **Receptador -** campo para informar o receptador responsável pelo processo.

- **Período iniciando em / Terminado em -** campo para informar o intervalo de datas de início e de finalização.

- **Tipo de processo -** campo para informar o tipo ou a fase do processo. As opções são:
  - Institucional;
  - Reunião Social;
  - Reunificação Familiar;
  - Sociedade Civil;
  - Sociedade Civil Simplificado;
  - Vagas de Emprego Sinalizado.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

- **Origem do processo -** campo para informar a localidade de origem. As opções são:
  - Assis Brasil – AC;
  - Boa Vista – RR;
  - Manaus – AM;
  - Pacaraima – RR;
  - Rio Branco – AC.

- **Entidade apoiadora -** campo para informar a entidade associada ao processo.

- **Região do processo -** campo para informar a região relacionada. As opções são:
  - Norte;
  - Nordeste;
  - Centro-Oeste;
  - Sudeste;
  - Sul;
  - Não identificado.

- **Estado (UF) do processo -** campo para informar a unidade federativa.

- **Cidade do processo -** campo para informar a cidade do processo.

- **Abrigo do ponto focal -** campo para informar o abrigo.

- **Responsável pelo cadastro -** campo para informar o usuário responsável pelo registro.

- **Status do processo -** campo para informar a situação atual. As opções são:
  - Retornado;
  - Apoio Social;
  - Embarque;
  - Arquivado;
  - Rev. Documental;
  - Rev. Final;
  - Rev. Agência;
  - FFT;
  - Interiorização;
  - Rascunho;
  - Iniciado.

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

- **Classificação -** campo para informar a classificação do processo. As opções são:
  - Não classificado;
  - Verde (fácil resolução);
  - Amarelo (média resolução);
  - Vermelho (difícil resolução).

- **Cancelar** – opção que, ao ser acionada, realiza a busca do(s) cadastro(s) do(s) imigrante(s), de acordo com o(s) parâmetro(s) informado(s).

- **Limpar** – opção que, ao ser acionada, limpa as informações preenchidas e permanece na mesma tela;

**Orientação sobre o período:** O intervalo máximo permitido para a pesquisa é de 1 ano. Altere as datas dentro desse intervalo de acordo com a necessidade da consulta.

## Processos por grau de dificuldade de resolução {#processos-por-grau-de-dificuldade-de-resolução}

Para c**onsultar os indicadores** da operação, acione o menu Processos e o submenu Indicador. O sistema apresenta os processos agrupados por:

- Grau de dificuldade de resolução após a interiorização.

- Por região e estado.

A visualização principal pode ser alternada por gráfico circular ou gráfico de pizza/donut, que demonstra a proporção de ocorrências por região.

![](img/acolhedor_43.png)

*Figura 10 – Painel de indicadores por região.*

O indicador é composto por:

</div>

---

<div class="page-2col">

{{< include _header-processos.md >}}

- **Gráfico circular -** apresenta a participação percentual das ocorrências pós-interiorização por região.

- **Legenda e rótulos -** identificam as regiões representadas no gráfico.

- **Indicador de data e versão -** informa a data do relatório e a versão do módulo, quando disponível.

As regiões apresentadas podem incluir Norte, Nordeste, Centro-Oeste, Sudeste, Sul e Não informado.

### Comportamento e interação

A visualização permite identificar rapidamente qual região concentra o maior percentual de ocorrências. Quando disponível, ao posicionar o cursor sobre uma fatia, o sistema poderá apresentar o percentual e o número absoluto de ocorrências.

Quando houver recurso de filtro ou detalhamento, o usuário poderá selecionar uma região para consultar os processos correspondentes. A legenda deve ser observada para relacionar corretamente cada cor à respectiva região.

</div>

---

<div class="title">

```{=html}
{{< include svg/title.svg >}}
```

<div class="top"></div>

<div class="middle">

# Usuários do Sistema {#usuários-do-sistema}

</div>

<div class="bottom"></div>

</div>

---

<div class="page-2col">

{{< include _header-usuarios.md >}}

## Usuários e Grupos {#usuários-e-grupos}

No menu **Manutenção**, acesse o submenu **Usuários e Grupos** para visualizar e gerenciar todos os usuários cadastrados no sistema.

![](img/acolhedor_44.png)

A tela apresenta uma lista com as principais informações de cada usuário:

- **Nome** – informa o nome completo do usuário.

- **E-mail** – informa o endereço de e-mail do usuário.

- **CPF** – informa o número do CPF utilizado para login.

- **Perfil** – informa o perfil/ nível de acesso atribuído no sistema.

- **Órgão** – informa o órgão ou instituição de origem do usuário.

- **Status** – informa a situação do cadastro (inativo ou ativo).

- **Data de cadastro** – informa quando o usuário foi incluído no sistema.

- **Último acesso** – indica a data e hora do último login realizado.

- **Ações** – apresenta ícones que permitem executar funções rápidas, como **Editar** dados ou **Bloquear** o usuário.

- Esse espaço foi pensado para oferecer uma visão clara e objetiva de todos os acessos cadastrados, facilitando tanto a consulta quanto a administração dos usuários do sistema.

</div>

---

<div class="page-2col">

{{< include _header-usuarios.md >}}

## Cadastrar Usuário {#cadastrar-usuário}

Para **adicionar** um novo usuário ao sistema, acione o botão **Novo**.

![](img/acolhedor_45.png)

Na tela **Cadastrar Usuário**, você encontrará os seguintes campos e opções:

- **Nome completo** – campo para informa o nome completo do usuário.

- **Guerra/ Apelido** – campo para informar o nome de guerra**/** apelido do usuário, caso aplicável.

- **E-mail** – campo para informar o endereço de e-mail do usuário.

- **Tratamento/ Posto Grad** – campo para informar a patente ou forma de tratamento do usuário.

- **Local/ Órgão** – campo para informar o local/ órgão de origem do usuário.

- **Telefone** – campo para informar o número de telefone do usuário.

- **CPF** – campo para informar o número do CPF do usuário.

- **Data Nasc** – campo para informar a data de nascimento do usuário.

- **Senha** – campo para informar a senha temporária de acesso ao sistema.

- **Confirmação** – campo para repetir a senha temporária para confirmação.

</div>

---

<div class="page-2col">

{{< include _header-usuarios.md >}}

- **Perfil** – campo para informa o perfil/ nível de acesso que o usuário terá no sistema.
  - Admin;
  - Chefe;
  - Processos;
  - Revisão;
  - Agência;
  - Logística;
  - Auditor;
  - Revisão Final;
  - Apoio social;
  - Cadastro;
  - Consulta.

Ao final, você pode escolher entre:

- **Cancelar** – opção que ao ser acionada, descarta os dados informados e retorna à lista de usuários.

- **Salvar** – opção que ao ser acionada, válida os dados preenchidos e conclui o cadastro do usuário no sistema.

Essa funcionalidade foi criada para tornar o processo de cadastro simples e objetivo, garantindo que cada usuário tenha o nível de acesso adequado e seguro.

</div>

---

<div class="page-2col">

{{< include _header-usuarios.md >}}

## Editar Cadastro de Usuário {#editar-cadastro-de-usuário}

Para **atualizar** as informações de um usuário já cadastrado ou **moderar** uma solicitação de acesso, acione o ícone **Editar** na coluna **Ações**.

Na tela **Editar Cadastro do Usuário**, você poderá visualizar e alterar os seguintes campos:

- **Nome completo** – campo para informa o nome completo do usuário.

- **Guerra/ Apelido** – campo para informar o nome de guerra**/** apelido do usuário, caso aplicável.

- **E-mail** – campo para informar o endereço de e-mail do usuário.

- **Tratamento/ Posto Grad** – campo para informar a patente ou forma de tratamento do usuário.

- **Local/ Órgão** – campo para informar o local/ órgão de origem do usuário.

- **Telefone** – campo para informar o número de telefone do usuário.

- **CPF** – campo para informar o número do CPF do usuário.

- **Data Nasc** – campo para informar a data de nascimento do usuário.

- **Senha** – campo para informar a senha temporária de acesso ao sistema.

- **Confirmação** – campo para repetir a senha temporária para confirmação.

- **Perfil** – campo para informa o perfil/ nível de acesso que o usuário terá no sistema.

Ao final, você pode escolher entre:

- **Cancelar** – opção que ao ser acionada, descarta as alterações realizadas e retorna à lista de usuários.

- **Salvar** – opção que ao ser acionada, válida os dados informados e aplica as alterações no cadastro do usuário.

Essa funcionalidade foi desenvolvida para simplificar o processo de edição, permitindo ajustes rápidos e seguros nos dados dos usuários, e possibilitar a análise da solicitação de acesso realizada externamente, atribuindo perfil equivalente.

</div>

---

<div class="page-2col">

{{< include _header-usuarios.md >}}

## Cadastre-se no Acolhedor {#cadastre-se-no-acolhedor}

Para **solicitar acesso** ao sistema, acesse a url [https://homol.acolhedor.mds.redes.unb.br/](https://homol.acolhedor.mds.redes.unb.br/)

e acione o botão **Cadastre-se no Acolhedor**.

![](img/acolhedor_46.png)

Na tela **Formulário de registro**, você poderá preencher as informações necessárias para solicitar acesso ao sistema.

Os campos disponíveis são:

- **Nome** – campo para informa o nome completo do usuário; *(campo obrigatório)*

- **Posto Grad/ Tratamento** – campo para informar a patente ou forma de tratamento do usuário; *(campo obrigatório)*

- **Órgão/ Local** – campo para informar o local/ órgão de origem do usuário;

- **CPF** – campo para informar o número do CPF do usuário. Preenchimento obrigatório; *(campo obrigatório)*

- **Telefone** – campo para informar o número de telefone do usuário;

- **E-mail** – campo para informar o endereço de e-mail do usuário; *(campo obrigatório)*

- **Senha** – campo para informar a senha temporária de acesso ao sistema. Preenchimento obrigatório; *(campo obrigatório)*

- **Confirmação** – campo para repetir a senha temporária para confirmação. Preenchimento obrigatório; *(campo obrigatório)*

- **Declaro estar de acordo com os Termo de Uso e Política de privacidade** – campo para informar o aceite o termo de uso e política de privacidade; *(campo obrigatório)*

</div>

---

<div class="page-2col">

{{< include _header-usuarios.md >}}

Ao final, você pode escolher entre:

- **Cadastrar** – opção que ao ser acionada, válida os dados preenchidos e conclui o cadastro da solicitação de acesso ao sistema.

- **Descartar** – opção que ao ser acionada, descarta os dados informados e retorna à tela inicial de login.

Essa funcionalidade foi criada para tornar o primeiro acesso ao sistema mais simples, seguro e ágil.

As **solicitações de acesso ao Sistema Acolhedor** são registradas inicialmente **sem perfil definido** e com **status “Inativo”**. Após o envio, o cadastro ficará **aguardando análise e aprovação do administrador**, que definirá o perfil de acesso apropriado antes da liberação do uso.

</div>

---

<div class="title back-cover">

```{=html}
{{< include svg/back-cover.svg >}}
```

<div class="top"></div>

<div class="middle"></div>

<div class="bottom">

<div class="logo">

![logos](img/logos.png)

</div>

</div>

</div>
