# ✂️ Agendamento para Barbearia

Sistema web para clientes de uma barbearia agendarem horário pelo celular: criam a conta, escolhem os serviços, o barbeiro, o dia e o horário, e confirmam pelo WhatsApp.

**[Acessar a aplicação](https://agendamento-barbearia-rust.vercel.app)**

![Tela de login da barbearia](docs/prints/login.jpg)

## Funcionalidades

- **Conta do cliente:** cadastro e login com e-mail e senha (Supabase Auth), com perfil criado automaticamente
- **Rota protegida:** a tela de agendamento só abre para quem está logado
- **Serviços com preço e duração:** corte, barba, cabelo + barba, sobrancelha, hidratação e pacote completo
- **Regra de combinação:** serviços que não combinam ficam bloqueados (ex.: o pacote completo não soma com outros)
- **Total automático:** valor e tempo total calculados conforme os serviços escolhidos
- **Barbeiro, data e horário:** horários separados em manhã, tarde e noite
- **Confirmação:** resumo do agendamento, gravado no Supabase, e botão para confirmar pelo WhatsApp

## Telas

<table>
  <tr>
    <td><img src="docs/prints/agendamento.jpg" alt="Tela de agendamento com serviços, barbeiros e horários" width="380"></td>
    <td><img src="docs/prints/mobile.jpg" alt="Serviço e barbeiro selecionados com o total no celular" width="300"></td>
  </tr>
  <tr>
    <td align="center">Agendamento</td>
    <td align="center">Total calculado no celular</td>
  </tr>
</table>

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| React 18 + TypeScript | Interface |
| Vite | Desenvolvimento e build |
| Tailwind CSS + shadcn/ui | Estilo e componentes |
| React Router | Rotas e rota protegida |
| TanStack Query | Estado de dados do servidor |
| Supabase | Autenticação, banco Postgres e Row Level Security |
| date-fns | Datas |
| Vercel | Hospedagem |

## Banco de dados

A migration em [`supabase/migrations`](supabase/migrations) cria a tabela `profiles` com **Row Level Security** (cada usuário só lê e edita o próprio perfil) e um trigger que cria o perfil no cadastro. Os agendamentos são gravados na tabela `agendamentos`.

## Como rodar

Pré-requisito: [Node.js](https://nodejs.org/) 18 ou mais novo.

```bash
git clone https://github.com/Rochagx/AgendamentoBarbearia.git
cd AgendamentoBarbearia
npm install
npm run dev
```

O projeto já aponta para o Supabase de demonstração. Para usar o seu, troque a URL e a chave pública (anon) em `src/integrations/supabase/client.ts` e aplique a migration.

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve o build localmente |

## Próximos passos

- Versionar a tabela `agendamentos` numa migration, com RLS
- Buscar os horários ocupados no banco (hoje a lista de ocupados é fixa no código)
- Painel para o barbeiro ver e gerenciar os agendamentos do dia

## Autor

Guilherme Rocha — [GitHub](https://github.com/Rochagx) · [LinkedIn](https://www.linkedin.com/in/guilherme-rocha-tech) · [Portfólio](https://guilhermerochadev-zeta.vercel.app)
