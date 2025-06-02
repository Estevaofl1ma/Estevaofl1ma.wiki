
#  Sistema de Doação de Alimentos

## Proposta do Projeto

Este projeto tem como objetivo desenvolver um sistema de doação de alimentos que conecte doadores (pessoas ou estabelecimentos com excedente de comida) O sistema busca reduzir o desperdício de alimentos e promover a solidariedade por meio de uma plataforma acessível e eficiente.

---

## Justificativa

De acordo com dados da ONU, cerca de 1,3 bilhão de toneladas de alimentos são desperdiçadas todos os anos, enquanto milhões de pessoas enfrentam insegurança alimentar. A proposta deste projeto se baseia na análise de mercado de plataformas colaborativas, como "Tem Açúcar?" e "Banco de Alimentos", que demonstram crescente aceitação de modelos baseados em solidariedade e compartilhamento de recursos.

Este sistema visa preencher lacunas desses modelos existentes, oferecendo:
- Interface simples para doadores e receptores.
- Buscar pontos de doação mapeados e designados dentro da localidade
- Notificações em tempo real.
- Sistema de avaliação para segurança e confiança.

---

##  Declaração do Problema

Alimentos em bom estado são frequentemente desperdiçados por famílias e estabelecimentos, enquanto muitas pessoas não têm o suficiente para se alimentar. Faltam ferramentas tecnológicas práticas que conectem diretamente doadores e receptores de forma simples, segura e eficiente.

---

##  Declaração da Solução

Criar uma aplicação web/mobile intuitiva que permita:
- Doador cadastrar alimentos disponíveis para doação.
- Receptor visualizar e reservar alimentos por localização.
- Notificações, avaliações e controle de histórico de doações.

---

## Requisitos Funcionais (alto nível)

- Cadastro e login de usuários.
- Diferenciação de perfis: doador e receptor.
- Cadastro de alimentos com informações detalhadas.
- Listagem de alimentos disponíveis com filtros.
- Reserva de alimentos por receptores.
- Notificações em tempo real.
- Sistema de avaliação entre usuários.

---

## Requisitos Não Funcionais

- Interface intuitiva e responsiva (web e mobile).
- Armazenamento seguro de dados com criptografia de senhas.
- Plataforma escalável com suporte a múltiplos acessos simultâneos.

---

##  Histórias de Usuário (exemplos)

###  Como doador:
> Quero cadastrar alimentos que sobram em minha casa para que alguém que precise possa aproveitá-los, evitando o desperdício.

### Como receptor:
> Quero visualizar alimentos próximos de mim com validade ainda boa, para que eu possa buscar e me alimentar com dignidade.

### Como ambos:
> Quero poder avaliar outros usuários para que a comunidade saiba quem são os doadores e receptores confiáveis.

# Diagrama de Negócios

![Doação de Alimentos](https://github.com/user-attachments/assets/b5b150f8-0adf-4cd5-85bc-05a78bb7f450)

## Atores do Processo

### Doador
- Pessoa física ou jurídica (como supermercados, restaurantes ou produtores).
- Responsável por iniciar o processo ao oferecer alimentos excedentes em condições apropriadas para consumo.

### Receptor / ONG
- Entidade responsável por receber, avaliar e organizar a distribuição dos alimentos.
- Atua como intermediária entre o doador e o beneficiário.
- Realiza a triagem de qualidade dos alimentos e cuida da logística de entrega.

### Beneficiário
- Pessoa ou família atendida pela ONG.
- Recebe os alimentos doados após o processo de análise e distribuição.

## Principais Atividades do Processo

### Faz Doação
O doador registra ou entrega os alimentos por meio da plataforma ou diretamente no ponto de coleta. Essa ação inicia o fluxo de doação.

### Analisa Qualidade do Alimento
A ONG realiza a triagem dos alimentos recebidos, verificando aspectos como:
- Data de validade;
- Condição de armazenamento;
- Tipo e categoria dos alimentos.

A análise assegura que apenas alimentos seguros cheguem aos beneficiários.

### Recebe a Doação
Etapa final do processo, na qual os alimentos aprovados são entregues às pessoas atendidas pelas ONGs.

## Visão Geral do Processo

Este fluxo de negócio busca garantir:
- Segurança e qualidade dos alimentos doados;
- Redução de desperdício;
- Distribuição eficiente e rastreável;
- Apoio a populações em situação de vulnerabilidade.

## Papel do Aplicativo

O sistema atua como uma plataforma de integração entre os participantes do processo:

```
Doador → Receptor/ONG → Beneficiário
```

Funcionalidades principais:
- Cadastro de doações e recebimentos;
- Registro e acompanhamento das análises de qualidade;
- Organização das entregas;
- Comunicação entre os atores envolvidos.

# Diagrama de Atividade

![Doação de Alimentos](https://github.com/user-attachments/assets/c15214f7-9994-4304-a6d6-fc5b9823ed18)

# Diagrama de Atividades – Processo de Doação de Alimentos

Este diagrama de atividades descreve o fluxo operacional do processo de doação de alimentos em uma plataforma que conecta doadores, ONGs (receptores) e beneficiários.

Ele ilustra as ações executadas por cada participante, as decisões envolvidas e o encadeamento das tarefas desde a oferta da doação até a retirada final pelo beneficiário.

## Participantes 

### Doador
- Responsável por iniciar o processo ao oferecer os alimentos.
- Atua até a entrega inicial.

### Receptor (ONG)
- Responsável pela triagem e validação dos alimentos.
- Decide se o item é apropriado para doação.
- Organiza a entrega para o beneficiário.

### Beneficiário
- Responsável por retirar os alimentos quando estes estiverem disponíveis e aprovados.

---

## Etapas do Processo

### 1. Doar alimento
O doador inicia o processo ao registrar ou entregar alimentos à ONG.

### 2. Receber alimento para análise
A ONG (receptor) registra o recebimento da doação para fins de triagem.

### 3. Analisar qualidade do alimento
A ONG avalia:
- Condições de higiene;
- Validade;
- Tipo de alimento;
- Conservação.

### 4. Decisão de qualidade
- **Se o alimento estiver impróprio**, ele é **devolvido ao doador** e o processo **é encerrado**.
- **Se o alimento estiver próprio**, segue-se para a próxima etapa.

### 5. Confirmar recebimento do alimento
A ONG confirma formalmente o recebimento e disponibilidade do item no sistema.

### 6. Retirar doação disponível
O beneficiário é notificado ou informado sobre a disponibilidade e realiza a retirada.

