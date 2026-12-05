# Campos AutoGestão

Sistema de gestão automotiva com interface web (`index.html`), recursos visuais e scripts SQL para banco de dados e armazenamento no **Supabase**.

## Estrutura do Pacote (`autog/`)

### Interface e Recursos Visuais
- `index.html` — Aplicação principal do sistema.
- `logo.png` — Logotipo do sistema.
- `background.jpg`, `background_clean.jpg`, `background_from_user_car.jpg`, `background_thumb.jpg` — Imagens de fundo e miniatura utilizadas na interface.

### Scripts SQL (Supabase)
Execute os scripts no **SQL Editor** do Supabase (recomenda-se fazer backup antes de aplicar alterações estruturais ou de segurança):

- `SEGURANCA_USUARIOS.sql` — Adiciona `owner_id`, ativa **Row Level Security (RLS)** e isola dados operacionais (`vehicles`, `sales`, `customers`, `finance`, `sellers`) por usuário autenticado.
- `DOCUMENTACAO_SETUP.sql` — Cria a tabela `public.vehicle_documents`, políticas RLS e o bucket privado `vehicle-documents` (arquivos PDF/imagem até 15 MB).
- `PRESERVAR_VENDAS_AO_EXCLUIR_VEICULO.sql` — Adiciona snapshot (`vehicle_label`, `plate`) em `public.sales` e ajusta a chave estrangeira de `vehicle_id` (`ON DELETE SET NULL`) para preservar o histórico de vendas ao excluir um veículo.
- `ATUALIZACAO_COR_VEICULO.sql` — Adiciona o campo `color` (`TEXT`) em `public.vehicles`.
- `ATUALIZACAO_CUSTOS_COMISSAO.sql` — Adiciona `extra_cost_notes` em `public.sales` e recalcula `net_profit` descontando valor de compra, custos extras e comissão.
- `etapa12.sql` — Cria `public.system_settings` e `public.system_feedback` com políticas RLS.
- `etapa12_chat_exclusao.sql` — Cria `public.system_feedback_messages` para chat nos relatos e restringe a exclusão de relatos a administradores aprovados.
- `etapa12_print.sql` — Adiciona `attachment_path` em `public.system_feedback` e cria o bucket privado `system-feedback` para anexos de print.

### Documentação Complementar no Pacote
- `README_SEGURANCA.md` — Guia de isolamento de contas por usuário.
- `README_DOCUMENTACAO.md` — Visão geral e configuração do módulo de documentação.
- `README_DOCUMENTACAO_MULTIPLOS.md` — Envio de múltiplos arquivos na aba Documentação.
- `README_DOCUMENTOS_POR_VEICULO.md` — Agrupamento visual de documentos por veículo.
- `README_PRESERVAR_VENDAS.md` — Instruções para preservar o histórico de vendas ao remover veículos.
- `LEIA-ME-COR-E-RELATORIO.md` — Detalhes sobre cor do veículo, detalhamento de vendas, impressão e exportação CSV.
- `LEIA-ME-ATUALIZACAO.md` — Detalhes sobre cálculo de lucro líquido, custos adicionais e comissão.

## Como Publicar e Atualizar
1. Faça backup do projeto e do banco de dados no Supabase antes de rodar migrações ou substituir arquivos.
2. Abra o **SQL Editor** no Supabase e execute os scripts `.sql` correspondentes às funcionalidades desejadas.
3. Publique ou substitua os arquivos da pasta `autog/` no ambiente de hospedagem mantendo as configurações existentes.
4. No navegador, force a atualização do cache com `Ctrl + F5` (ou `Cmd + Shift + R`).
