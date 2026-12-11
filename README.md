# GestorBarb

O **GestorBarb** é uma aplicação web desenvolvida para simplificar o agendamento de serviços em barbearias e auxiliar a gestão da rotina do estabelecimento.

O sistema reúne uma área pública para apresentação da barbearia e realização de reservas com uma área administrativa para acompanhar os agendamentos e definir horários de atendimento.

## Sobre o projeto

A aplicação foi criada para centralizar a experiência de agendamento dos clientes e reduzir a necessidade de confirmação manual por telefone ou mensagens. O fluxo permite escolher um serviço, localizar um barbeiro disponível, selecionar data e horário e informar os dados necessários para a reserva.

No painel administrativo, o gestor pode visualizar a agenda, acompanhar os clientes e atualizar o status de cada atendimento. Também é possível configurar o horário de funcionamento, os intervalos de almoço, os dias de trabalho e os bloqueios individuais de cada profissional.

## Funcionalidades

### Área do cliente

- Visualização das informações e destaques da barbearia
- Consulta dos serviços oferecidos
- Seleção de barbeiro
- Escolha de data e horário disponível
- Agendamento com nome, telefone e observações
- Bloqueio automático de horários ocupados
- Exibição do status de abertura da barbearia
- Consulta de reservas informando o número de telefone
- Contato rápido por WhatsApp

### Área administrativa

- Login administrativo
- Visualização dos agendamentos por data
- Atualização em tempo real da agenda
- Alteração do status do atendimento
- Configuração da disponibilidade por barbeiro
- Cadastro de dias abertos e datas bloqueadas
- Cadastro de horários de almoço e intervalos de atendimento
- Bloqueio manual de horários específicos

## Status dos agendamentos

Cada agendamento pode possuir um dos seguintes estados:

- `Reservado`
- `Confirmado`
- `Compareceu`
- `Cancelado`
- `Não compareceu`

## Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| React 19 | Construção da interface |
| TypeScript | Tipagem e segurança no desenvolvimento |
| Vite | Servidor de desenvolvimento e empacotamento |
| Tailwind CSS | Estilização da interface |
| Firebase Firestore | Armazenamento e sincronização dos dados |
| date-fns | Manipulação e formatação de datas |
| Motion | Animações e transições |
| Lucide React | Ícones da interface |

## Arquitetura

A aplicação utiliza componentes React organizados por tela e funcionalidade. Os dados persistentes são acessados por funções centralizadas no serviço `src/services/firestore.ts`, enquanto os tipos compartilhados ficam em `src/types.ts`.

```text
src/
├── components/       Telas e componentes da interface
├── services/         Integração com o Firebase/Firestore
├── constants.ts      Constantes administrativas
├── firebase.ts       Configuração e inicialização do Firebase
├── types.ts          Tipos e interfaces da aplicação
└── App.tsx           Navegação e composição principal
```

## Pré-requisitos

- Node.js 18 ou superior
- npm
- Um projeto Firebase com o Firestore habilitado

## Como executar o projeto

1. Clone o repositório:

   ```bash
   git clone https://github.com/leonrd01/GestorBarb.git
   cd GestorBarb
   ```

2. Instale as dependências:

   ```bash
   npm install
   ```

3. Configure o Firebase no arquivo `src/firebase.ts`.

4. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

5. Acesse `http://localhost:3000` no navegador.

## Configuração do Firebase

A configuração inicial está em `src/firebase.ts`. Para usar um projeto próprio, substitua o objeto `firebaseConfig` pelas credenciais fornecidas pelo console do Firebase e habilite o Firestore.

Em seguida, habilite o Firestore e configure as regras de segurança conforme o ambiente. O aplicativo utiliza as seguintes coleções:

| Coleção | Uso |
| --- | --- |
| `services` | Serviços, preços e duração |
| `barbers` | Nome, foto e especialidade dos barbeiros |
| `barber_availability` | Horários, dias de atendimento e bloqueios |
| `appointments` | Agendamentos, dados do cliente e status |

Os agendamentos são documentados com campos como `clientName`, `clientPhone`, `clientPhoneNormalized`, `serviceId`, `barberId`, `date`, `time`, `status` e `notes`.

## Painel administrativo

Neste momento, o acesso administrativo utiliza as credenciais definidas em `src/constants.ts`.

> **Importante:** as credenciais atuais são apenas para demonstração e ficam disponíveis no código do navegador. Em ambiente de produção, esse acesso deve ser substituído por Firebase Authentication e por regras de segurança no Firestore.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento na porta 3000 |
| `npm run build` | Gera a versão de produção na pasta `dist` |
| `npm run preview` | Executa localmente a versão de produção |
| `npm run lint` | Executa a verificação de tipos do TypeScript |
