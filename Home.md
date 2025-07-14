
# Sistema de Doação de Alimentos

## Proposta do Projeto

Este projeto tem como objetivo desenvolver um sistema de doação de alimentos que conecte doadores (pessoas ou estabelecimentos com excedente de comida) a pontos de coleta e distribuição operados por ONGs. A plataforma visa reduzir o desperdício de alimentos e promover a solidariedade de forma acessível e eficiente.

Importante destacar que os **beneficiários** são **pessoas em situação de rua**, que **não possuem acesso direto ao aplicativo**. Assim, a **ONG atua como intermediária** entre o doador e o beneficiário, recebendo e distribuindo os alimentos de forma organizada.

---

## Justificativa

De acordo com dados da ONU, cerca de 1,3 bilhão de toneladas de alimentos são desperdiçadas todos os anos, enquanto milhões de pessoas enfrentam insegurança alimentar. A proposta deste projeto se baseia na análise de mercado de plataformas colaborativas, como "Tem Açúcar?" e "Banco de Alimentos", que demonstram crescente aceitação de modelos baseados em solidariedade e compartilhamento de recursos.

Este sistema visa preencher lacunas desses modelos existentes, oferecendo:

* Interface simples para doadores e ONGs.
* Mapeamento de pontos de doação físicos por localidade.
* Notificações em tempo real para doadores e ONGs.
* Sistema de avaliação para reforçar segurança e confiança.

---

## Declaração do Problema

Alimentos em bom estado são frequentemente desperdiçados por famílias e estabelecimentos, enquanto muitas pessoas não têm o suficiente para se alimentar. Faltam ferramentas tecnológicas práticas que conectem diretamente doadores a organizações responsáveis por distribuir alimentos a quem mais precisa.

---

## Declaração da Solução

Criar uma aplicação web/mobile intuitiva que permita:

* Doador cadastrar alimentos disponíveis para doação.
* ONG visualizar e reservar alimentos por localização.
* Notificações, avaliações e controle de histórico de doações.
* Beneficiários, mesmo sem acesso à tecnologia, serem atendidos via cadastro e logística das ONGs.

---

## Requisitos Funcionais (alto nível)

* Cadastro e login de usuários.
* Diferenciação de perfis: doador e ONG.
* Cadastro de alimentos com informações detalhadas.
* Listagem de alimentos disponíveis com filtros.
* Reserva de alimentos pelas ONGs.
* Notificações em tempo real.
* Sistema de avaliação entre doadores e ONGs.

---

## Requisitos Não Funcionais

* Interface intuitiva e responsiva (web e mobile).
* Armazenamento seguro de dados com criptografia de senhas.
* Plataforma escalável com suporte a múltiplos acessos simultâneos.

---

## Histórias de Usuário (exemplos)

### Como doador:

> Quero cadastrar alimentos que sobram em minha casa para que alguém que precise possa aproveitá-los, evitando o desperdício.

### Como ONG:

> Quero visualizar alimentos próximos de mim com validade ainda boa, para que eu possa recolhê-los e distribuir às pessoas em situação de rua.

### Como ambos:

> Quero poder avaliar outros usuários para que a comunidade saiba quem são os doadores e ONGs confiáveis.

---

# Diagrama de Negócios

![Diagrama de Negócio](https://github.com/user-attachments/assets/b5b150f8-0adf-4cd5-85bc-05a78bb7f450)

## Atores do Processo

### Doador

* Pessoa física ou jurídica (como supermercados, restaurantes ou produtores).
* Responsável por iniciar o processo ao oferecer alimentos excedentes em condições apropriadas para consumo.

### Receptor / ONG

* Entidade responsável por receber, avaliar e organizar a distribuição dos alimentos.
* Atua como ponte entre o doador e o beneficiário.
* Realiza a triagem de qualidade dos alimentos e cuida da logística de entrega.

### Beneficiário

* Pessoa em situação de rua ou vulnerabilidade social.
* Recebe os alimentos por meio da ONG, sem necessidade de acesso à tecnologia.

---

## Principais Atividades do Processo

### Faz Doação

O doador registra os alimentos na plataforma ou entrega diretamente em um ponto de coleta da ONG. Essa ação inicia o fluxo de doação.

### Analisa Qualidade do Alimento

A ONG realiza a triagem dos alimentos recebidos, verificando:

* Data de validade;
* Condição de armazenamento;
* Tipo e categoria dos alimentos.

A análise assegura que apenas alimentos seguros cheguem aos beneficiários.

### Recebe a Doação

Etapa final do processo, na qual os alimentos aprovados são entregues pela ONG às pessoas em situação de vulnerabilidade.

---

## Visão Geral do Processo

Este fluxo de negócio busca garantir:

* Segurança e qualidade dos alimentos doados;
* Redução de desperdício;
* Distribuição eficiente e rastreável;
* Apoio a populações em situação de vulnerabilidade social.

---

## Papel do Aplicativo

O sistema atua como uma plataforma de integração entre os participantes do processo:

```
Doador → Receptor/ONG → Beneficiário (sem acesso direto ao app)
```

Funcionalidades principais:

* Cadastro de doações e recebimentos;
* Registro e acompanhamento das análises de qualidade;
* Organização das entregas;
* Comunicação entre os atores envolvidos.

---

# Diagrama de Atividade

![Diagrama de Atividade](https://github.com/user-attachments/assets/c15214f7-9994-4304-a6d6-fc5b9823ed18)

## Diagrama de Atividades – Processo de Doação de Alimentos

Este diagrama representa o fluxo operacional do processo de doação, com destaque para as responsabilidades de cada participante:

### Participantes

* **Doador**: Realiza o cadastro e entrega dos alimentos.
* **ONG (Receptor)**: Responsável pela triagem, confirmação e logística da entrega.
* **Beneficiário**: Recebe os alimentos presencialmente da ONG.

---

## Etapas do Processo

### 1. Doar alimento

O doador registra e entrega alimentos à ONG.

### 2. Receber alimento para análise

A ONG confirma o recebimento para fins de triagem.

### 3. Analisar qualidade do alimento

São avaliados:

* Condições de higiene;
* Validade;
* Tipo e conservação dos itens.

### 4. Decisão de qualidade

* Se **impróprio**, o alimento é devolvido ao doador e o processo é encerrado.
* Se **próprio**, passa à etapa seguinte.

### 5. Confirmar recebimento do alimento

A ONG confirma a aceitação formal e registra no sistema.

### 6. Retirar doação disponível

A ONG organiza a entrega direta do alimento ao beneficiário (sem uso da plataforma pelo destinatário final).

---

## Modelagem de Classes

### Diagrama de Classe

<img width="1764" height="1772" alt="Diagrama de Classes - Sistema Doador de Alimento" src="https://github.com/user-attachments/assets/eff8f721-bfc7-4a9c-820b-80dc2d991621" />

O sistema de doação de alimentos é composto por entidades fundamentais que representam os principais participantes e processos envolvidos na coleta, análise, armazenamento e distribuição de alimentos. A classe Doador representa a pessoa física ou jurídica responsável por realizar doações de alimentos, contendo informações como nome, e-mail, telefone e status de cadastro, que pode ser pendente, aprovado ou rejeitado. A ONG, representada pela classe ONG, é a organização responsável por gerenciar o processo de recebimento, análise e distribuição dos alimentos. Cada ONG está associada a um Endereco, modelado como uma composição, pois não existe fora da ONG.

As doações são registradas por meio da classe Doacao, que possui uma data e um status, e compõem obrigatoriamente um ou mais objetos da classe Alimento, ou seja, os alimentos só existem dentro de uma doação. Cada alimento possui atributos como nome, validade, quantidade e dois campos enumerados: StatusAlimento (aguardando análise, aprovado, rejeitado ou entregue) e TipoAlimento (perecível, não perecível, bebida ou pronto para consumo). Além disso, cada alimento pertence a uma Categoria, como frutas, grãos ou laticínios, que ajuda na organização e filtragem dos itens armazenados.

Os alimentos doados são armazenados nos estoques gerenciados pela ONG. A classe Estoque representa esse controle, contendo as datas de entrada e saída dos alimentos, além da quantidade atual disponível. A ligação entre estoque e alimento é uma associação, pois os alimentos são oriundos da doação e apenas referenciados pelo estoque. A ONG também é responsável por realizar análises de qualidade dos alimentos por meio da classe Analise, que contém informações como data, resultado, observações e o responsável técnico. Cada análise está diretamente ligada a um único alimento.

A distribuição dos alimentos é feita por meio de PontosDeDistribuicao, que são locais organizados pela ONG para atender os beneficiados. Cada ponto possui informações como nome, data, local, responsável, horário de início e fim, status e observações da operação. Esses pontos atendem diversos Beneficiados, que são pessoas em situação de vulnerabilidade social. Cada beneficiado possui nome e uma situação específica representada por um enum (SituacaoBeneficiado), como em situação de rua, desempregado, refugiado, baixa renda, entre outros. A relação entre beneficiados e pontos de distribuição é muitos-para-muitos, permitindo que uma pessoa possa ser atendida por diferentes pontos ao longo do tempo.






