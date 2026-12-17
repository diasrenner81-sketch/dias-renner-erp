# Dias Renner Veículos

Aplicativo de gestão para uma agência. Publicação inicial em https://dias-renner-erp.vercel.app, com servidor Next.js na Vercel e PostgreSQL e Auth no Supabase. O ZIP contém o código do aplicativo, testes, imagens e migração. Dados da agência, chaves e senhas ficam fora do pacote.

## Uso pela equipe

1. Entre com o nome de usuário e a senha temporária individual. Escolha uma senha pessoal com letras e números e pelo menos 12 caracteres. Faça login outra vez.
2. Em **Fluxo de caixa → Novo movimento**, informe o saldo inicial de cada conta na data de corte. Se lançar compras e pagamentos históricos, use os saldos anteriores a eles para não descontar as saídas duas vezes.
3. Em **Pessoas**, registre clientes, fornecedores e funcionários. Os nomes viram sugestões nos formulários.
4. Use **Compras → Nova compra** para registrar uma entrada. Em uma compra a prazo, informe o primeiro vencimento, o número de parcelas e a entrada já paga. Os valores são em reais. O sistema guarda centavos inteiros.
5. Em **Estoque**, selecione o veículo para ajustar preço e situação, incluir foto comercial ou documento interno, lançar gastos e vender. Observações comerciais, fotos e placa são visíveis para Paulo. Não publique dados particulares nesses campos.
6. Para uma despesa do carro, use **Gastos por veículo**. Para luz, internet, salários ou aluguel, use **Despesas**. A recorrência gera lançamentos mensais pelo número indicado de meses. Apenas a primeira ocorrência pode ser paga na criação. A data do lançamento é a competência e, quando à vista, também é a data da baixa.
7. Registre o valor bruto da venda, inclusive a troca. A avaliação da troca reduz o pagamento devido e abre outra ficha de estoque. As taxas e comissões informadas serão contas a pagar. Use **Contas → Dar baixa** quando o dinheiro entrar ou sair. Uma baixa pode ser parcial.
8. A conciliação em **Fluxo de caixa** é manual. Confira a movimentação com o extrato antes de marcá-la. Para corrigir um lançamento financeiro, use **Histórico → Estornar**. Desfaça primeiro as conciliações e baixas vinculadas. O estorno de uma despesa recorrente cancela a série inteira.
9. Em **Relatórios**, selecione o mês e o tipo. O fechamento completo reúne 12 seções em PDF, abas de Excel ou blocos de CSV. Estoque e títulos pendentes mostram a posição atual. Os filtros de pesquisa das listas são locais. Exporte o relatório completo do período. A opção de ocultar valores é visual e não altera os arquivos.
10. Em **Renner AI**, experimente “Como lançar a luz?”, “Quanto lucramos?” e “Como gerar o Excel?”. O botão de orientação leva à tela correspondente e destaca os controles. Você revisa e confirma cada operação.

Erivaldo e Henrique são administradores. Paulo vê apenas o catálogo comercial, a ajuda correspondente e a própria conta. Em **Configurações**, administradores podem bloquear ou reativar outro usuário. A recuperação de senha requer o administrador técnico do Supabase. Os logins usam identificadores internos sem caixa de correio.

## Como os resultados são calculados

- O saldo de caixa soma movimentos efetivos até hoje. Uma transferência gera saída e entrada pelo mesmo valor. Saldo inicial, aportes e retiradas não entram no resultado.
- O investimento em estoque soma as compras em aberto no estoque e os gastos associados, pagos ou não.
- O resultado direto de um veículo usa a venda menos aquisição, gastos, comissão e taxas. Antes da venda, a projeção usa o anúncio e o custo acumulado. A margem divide o resultado pelo preço.
- A DRE usa a competência. Compra e preparação entram no custo do mês da venda. Custos posteriores reduzem o resultado do mês em que ocorreram. A ficha mantém o resultado acumulado. O fechamento bloqueia alterações financeiras na competência até a reabertura.
- O resultado gerencial inclui apenas os tributos e despesas informados. A aplicação não apura automaticamente tributos, folha legal ou documentos fiscais.

## Desenvolvimento e operação

Use Node.js 24 e npm. Instale com `npm ci`. Execute `npm test` para validar os cenários isolados e `npm run build` para verificar a compilação. Para trabalhar localmente, use uma base de homologação e `npm run dev`. A produção exige HTTPS. As variáveis no servidor são `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` e `DR_SERVER_KEY`. Não use prefixos públicos para as chaves. A equipe da Vercel deve preservar as variáveis sensíveis na republicação. Não gere outra chave para o banco ativo.

Para um projeto novo e vazio, aplique uma vez a migração em `supabase/migrations` pelo painel Supabase. Execute `node scripts/init.mjs` com as três variáveis acima e a variável temporária `SUPABASE_SECRET_KEY` da base nova somente em ambiente privado. O script cria os logins no Auth e grava duas saídas locais privadas em uma pasta nova fora do repositório. Execute o SQL gerado no editor SQL do mesmo projeto para vincular os perfis. Entregue cada senha individualmente, apague as cópias provisórias e retire a chave de administração do ambiente. Não execute a inicialização no projeto publicado. Mudar DR_SERVER_KEY também exige reconfigurar o vínculo de acesso e os identificadores internos do Auth.

A função de servidor exige sessão do Supabase, confirma perfil ativo e versão de gravação e chama uma função privada. O banco mantém eventos imutáveis pelo aplicativo e um catálogo comercial separado, sem custos, documentos e receitas. O histórico financeiro e a projeção são atualizados em transação. Anexos ficam na tabela privada dr.files e aceitam até 2 MB cada. A proteção de linha das tabelas privadas nega acesso direto. A API centraliza as validações. A sessão utiliza cookie HttpOnly e renovação de token por até oito horas.

As orientações e cálculos comuns usam regras e um classificador local de intenções por similaridade com exemplos em português, no servidor. Para dúvidas não reconhecidas, a aplicação tenta classificar a pergunta via Vercel AI Gateway usando a identidade OIDC do projeto, com limite de 40 tentativas diárias por conta. Envia texto com mascaramento parcial, nome da aba e instruções permitidas, sem a base de lançamentos. Evite dados sensíveis nas perguntas. Sem créditos ou acesso ao modelo, a ajuda local continua disponível. O assistente não escreve no banco financeiro.

O modelo atende uma agência e carrega o histórico administrativo em memória. Acompanhe uso, latência, tamanho dos anexos, limites de resposta da hospedagem e cotas do banco. Antes de um uso de grande volume, adote paginação no servidor, migre arquivos para armazenamento de objetos e teste a restauração de backups. A equipe deve definir a retenção e validar o fechamento com a contabilidade. Sem emissão de NF-e, integração bancária automática, portais de anúncios, folha fiscal, recuperação automática por e-mail ou gestão de várias filiais nesta versão.

## Imagens

Logomarca original fornecida pela Dias Renner Veículos. Fotografias ilustrativas da tela de entrada do Unsplash, que não representam o estoque.

- https://images.unsplash.com/photo-1503376780353-7e6692767b70
- https://images.unsplash.com/photo-1494976388531-d1058494cdd8
- https://unsplash.com/photos/porsche-car-parked-on-grassy-field-at-dusk-YZmqRtAyWbg
