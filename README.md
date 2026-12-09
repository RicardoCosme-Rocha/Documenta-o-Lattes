# Documentação da Plataforma Lattes (Currículo Lattes)

Trabalho de Documentação — Prof. João Pedro Santos Rodrigues

**Equipe:** Clara Mirian, Isabella Lobo, Jean Mota, Robert Gonçalves e Ricardo Cosme

**Curso:** Bacharelado em Sistemas de Informação — IFNMG Campus Januária

---

## 1. O que é o sistema

A Plataforma Lattes é o sistema do CNPq (Conselho Nacional de Desenvolvimento Científico e Tecnológico) onde pesquisadores, professores e estudantes brasileiros cadastram o próprio currículo acadêmico. O currículo cadastrado ali é o **Currículo Lattes**.

Hoje ele é praticamente obrigatório no meio acadêmico do Brasil. É pedido em processo seletivo de mestrado e doutorado, em solicitação de bolsa, em edital de pesquisa e em concurso para professor.

O sistema **não tem uma documentação pública completa**. Existem páginas de ajuda para quem usa, mas não existe um documento técnico explicando como ele é por dentro. Por isso este trabalho junta o que dá para observar de fora: as telas, os links, o arquivo XML que o próprio Lattes exporta e o comportamento do sistema.

![Tela inicial da Plataforma Lattes](imagens/01-tela-inicial.png)

> Imagem 1: página inicial da Plataforma Lattes.

---

## 2. Para que serve

- Guardar num único lugar a vida acadêmica e profissional da pessoa.
- Deixar o currículo público, para que qualquer um possa consultar.
- Servir de base para o CNPq e outras instituições avaliarem pesquisadores (bolsas, editais, grupos de pesquisa).
- Permitir que as instituições (universidades, institutos) importem os dados dos seus professores e alunos.

---

## 3. Quem usa

| Tipo de usuário | O que faz no sistema |
|---|---|
| Pesquisador / professor / estudante | Cadastra e atualiza o próprio currículo |
| Quem só quer consultar | Busca e lê currículos públicos |
| Instituições e agências de fomento | Consultam e importam dados para avaliação e relatórios |
| Administração do CNPq | Mantém a plataforma e as regras de preenchimento |

---

## 4. Como deveria funcionar

### 4.1 Visão geral do uso

```mermaid
flowchart TD
    A[Pessoa acessa o Lattes] --> B{Já tem currículo?}
    B -- Não --> C[Cadastro com CPF e dados pessoais]
    C --> D[Cria o currículo]
    B -- Sim --> E[Login com CPF e senha]
    D --> F[Preenche as seções do currículo]
    E --> F
    F --> G[Salva as informações]
    G --> H[Currículo atualizado e público]
    H --> I[Outras pessoas e instituições consultam]
```

### 4.2 Fluxo de atualização do currículo

```mermaid
sequenceDiagram
    actor U as Usuário
    participant W as Site do Lattes
    participant S as Servidor
    participant B as Banco de dados

    U->>W: Faz login (CPF e senha)
    W->>S: Envia credenciais
    S->>B: Confere o usuário
    B-->>S: Usuário válido
    S-->>W: Libera o acesso
    U->>W: Edita uma seção (ex.: artigo publicado)
    W->>S: Envia os dados
    S->>B: Grava e atualiza data do currículo
    B-->>S: Confirmação
    S-->>W: Mostra "dados salvos"
    W-->>U: Currículo atualizado
```

### 4.3 Como outra pessoa consulta

```mermaid
flowchart LR
    A[Visitante] --> B[Busca por nome ou assunto]
    B --> C[Lista de resultados]
    C --> D[Escolhe um pesquisador]
    D --> E[Confirma o captcha]
    E --> F[Vê o currículo completo]
```

![Tela de busca de currículos](imagens/02-busca-curriculo.png)

> Imagem 2: busca de currículos na Plataforma Lattes.

---

## 5. Estrutura do currículo

O currículo é dividido em blocos. Os principais são:

| Bloco | O que tem dentro |
|---|---|
| Dados gerais | Nome, identificação, endereço profissional, formação acadêmica, atuação profissional, áreas de atuação, idiomas |
| Produção bibliográfica | Artigos, livros, capítulos, trabalhos em eventos |
| Produção técnica | Softwares, patentes, produtos, processos |
| Outra produção | Orientações, bancas, eventos organizados |
| Dados complementares | Participação em bancas, projetos, prêmios e títulos |

![Seções de edição do currículo](imagens/03-secoes-curriculo.png)

> Imagem 3: menu de seções que a pessoa preenche.

---

## 6. Análise técnica (o que dá para ver por dentro)

> **Importante:** o código-fonte do Lattes é fechado, ou seja, não é possível abrir e ler o código como num projeto de GitHub. A análise abaixo foi feita pelo lado de fora: observando as páginas, os links, o arquivo XML exportado e o que o CNPq divulga. O que eu **não consegui confirmar** está marcado como tal.

### 6.1 Banco de dados

- O CNPq **não divulga** qual banco de dados o Lattes usa. *(não confirmado)*
- Pelo comportamento, os dados são guardados de forma estruturada, já que cada currículo tem seções bem definidas e é possível exportar tudo em XML.
- Cada currículo tem um **número identificador de 16 dígitos**, que funciona como chave única do pesquisador.
- O currículo guarda a **data e a hora da última atualização**, e é por isso que o sistema mostra "Última atualização do currículo em ...".

Para entender como os dados se relacionam, montei um diagrama a partir da estrutura do XML exportado:

```mermaid
erDiagram
    CURRICULO ||--|| DADOS_GERAIS : possui
    CURRICULO ||--o{ PRODUCAO_BIBLIOGRAFICA : possui
    CURRICULO ||--o{ PRODUCAO_TECNICA : possui
    CURRICULO ||--o{ OUTRA_PRODUCAO : possui
    CURRICULO ||--o{ DADOS_COMPLEMENTARES : possui
    DADOS_GERAIS ||--o{ FORMACAO_ACADEMICA : tem
    DADOS_GERAIS ||--o{ ATUACAO_PROFISSIONAL : tem
    DADOS_GERAIS ||--o{ AREA_ATUACAO : tem

    CURRICULO {
        string numero_identificador
        string data_atualizacao
        string hora_atualizacao
    }
    DADOS_GERAIS {
        string nome_completo
        string nacionalidade
        string resumo
    }
```

> Esse diagrama representa a estrutura **lógica** (do XML). Não significa que as tabelas reais do banco sejam exatamente assim.

### 6.2 Formato de dados: XML

O Lattes permite baixar o currículo em **XML**. Esse é o formato que as instituições usam para importar currículos de forma automática. A raiz do arquivo é o elemento `CURRICULO-VITAE`, com atributos como o número identificador e a data de atualização.

Exemplo simplificado da estrutura:

```xml
<CURRICULO-VITAE NUMERO-IDENTIFICADOR="0000000000000000"
                 DATA-ATUALIZACAO="01122026"
                 HORA-ATUALIZACAO="120000">
    <DADOS-GERAIS NOME-COMPLETO="Nome do Pesquisador">
        <FORMACAO-ACADEMICA-TITULACAO>...</FORMACAO-ACADEMICA-TITULACAO>
        <ATUACOES-PROFISSIONAIS>...</ATUACOES-PROFISSIONAIS>
    </DADOS-GERAIS>
    <PRODUCAO-BIBLIOGRAFICA>...</PRODUCAO-BIBLIOGRAFICA>
    <DADOS-COMPLEMENTARES>...</DADOS-COMPLEMENTARES>
</CURRICULO-VITAE>
```

### 6.3 Frameworks e linguagens

- O CNPq **não divulga** quais frameworks e linguagens o Lattes usa. *(não confirmado)*
- O que dá para dizer com segurança é que é uma **aplicação web**, acessada pelo navegador, com páginas geradas no servidor. A parte visual é HTML, CSS e JavaScript, como em qualquer site.
- Dá para ver nos endereços das páginas (as URLs) que a consulta de currículos passa por um endereço próprio, com o identificador do pesquisador no próprio link.

### 6.4 APIs e integrações

- O CNPq disponibiliza, para instituições cadastradas, um **serviço web** para consultar currículos, como verificar a data de atualização e baixar o currículo em XML. O acesso é restrito e exige autorização, **não é uma API aberta** como as de redes sociais.
- Existem ferramentas feitas pela comunidade que leem o XML do Lattes (como o *scriptLattes* e extratores usados por universidades) para gerar relatórios e estatísticas. Essas ferramentas **não são do CNPq**, só consomem o arquivo que o próprio Lattes exporta.
- Na consulta pública, o sistema usa **captcha** para evitar que programas baixem currículos em massa.

### 6.5 Segurança e acesso

- Acesso ao cadastro com **CPF e senha**.
- Currículo **público por padrão**, mas alguns dados pessoais (como o endereço residencial) ficam ocultos.
- Captcha na consulta de currículos.

---

## 7. Pontos fortes e limitações

**Pontos fortes**
- É padrão nacional: todo mundo da área acadêmica já conhece.
- O XML facilita a integração com sistemas das instituições.
- Centraliza a produção científica num lugar só.

**Limitações**
- Sem documentação técnica pública.
- Sem API aberta para qualquer desenvolvedor.
- Preenchimento manual e demorado, o que faz muito currículo ficar desatualizado.
- O visual e a navegação são antigos se comparados a sistemas atuais.

---

## 8. Conclusão

O Currículo Lattes é um sistema importante e muito usado, mas pouco documentado. Este README reúne o que foi possível entender sobre o funcionamento, a estrutura dos dados e as integrações a partir do que o sistema mostra por fora. Como o código é fechado, as partes de banco de dados e frameworks ficaram sem confirmação oficial, e isso está dito de forma clara ao longo do texto.

---

## Referências

- Plataforma Lattes (CNPq): https://lattes.cnpq.br
- Página de ajuda e informações da Plataforma Lattes no site do CNPq
- Exemplo de XML exportado do próprio currículo (usado para montar a estrutura da seção 6)
