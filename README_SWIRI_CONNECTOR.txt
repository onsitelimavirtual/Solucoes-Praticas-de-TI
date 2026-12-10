TI SUPORTE AVANÇADO V10.3 PROFESSIONAL — SWIRI CONNECTOR

CONTEÚDO
- index.html: aplicação V10.3 com conector SWIRI opcional.
- sw.js: cache PWA atualizado para V10.3.

INTEGRAÇÃO
1. No SWIRI, crie/ative uma integração no workspace e emita a credencial pelo fluxo administrativo de integração (rota provision do swiri-ingest). Copie o token, exibido uma única vez.
2. No TI Suporte, abra Integração SWIRI, cole o token e clique em Conectar nesta sessão. O token não é persistido no localStorage nem em backups.
3. Teste conectividade.
4. Marque as categorias que deseja compartilhar e clique em Enviar dados selecionados.
5. Para revogar o acesso, use a função de revogação da integração no SWIRI e também Desconectar no TI Suporte.

ENDPOINT PADRÃO
https://xacuawtdrdqjoyxmkykg.supabase.co/functions/v1/swiri-ingest

REQUISITOS DO SWIRI
- Integração ativa e credencial emitida no workspace correto.
- Origem web do TI Suporte incluída em SWIRI_ALLOWED_ORIGINS na Edge Function swiri-ingest. A configuração observada atualmente permite https://onsitelimavirtual.github.io por padrão. Se publicar em outro domínio, inclua a origem exata no segredo/variável SWIRI_ALLOWED_ORIGINS (lista separada por vírgulas) e faça redeploy da função.
- A credencial deve ser de integração vinculada ao workspace que receberá a telemetria.
- Para o tratamento de fallback específico do coletor, configure o provider da integração como swiri-collector; caso contrário, os eventos ainda são recebidos e avaliados pelas regras de detecção habilitadas, mas não recebem o fallback especial do coletor.

ESCOPO E LIMITES
- Integração independente e opt-in. Sem sincronização reversa.
- Envio manual de ativos e incidentes como eventos de telemetria. O conector não cria nem atualiza automaticamente registros em swiri_assets; a vinculação a ativos do Digital Twin exige cadastro/mapeamento no SWIRI com asset_key correspondente.
- O conector não chama analyze_behavior nem simulate_impact automaticamente. A análise UEBA exige evento/ator e histórico mínimo; a simulação do Digital Twin exige ativos e dependências cadastrados no SWIRI.
- Não envia backup, notas, responsável, solução, descrição completa de incidentes ou inventário bruto do Windows.
- Nenhuma ação corretiva é executada.
- A credencial fica em sessionStorage durante a sessão; não é criptografia de dados locais. Não compartilhe o dispositivo/sessão.

PUBLICAÇÃO
Substitua os arquivos da versão anterior pelos arquivos deste pacote, mantendo os demais recursos estáticos (manifest, ícones, logos e coletor). Atualize o coletor para o nome V10.3 se ele for incluído no pacote. Publique em HTTPS.

QA REALIZADO NESTA ENTREGA
- Verificação estrutural dos pontos de inserção do HTML.
- Verificação sintática do JavaScript embutido com Node.js.
- Verificação sintática do service worker com Node.js.
- Verificação de que a credencial não é gravada no localStorage nem incluída em backup.
- Não foi executado envio real contra workspace de produção; depende da credencial, do provider e da origem autorizada.
- Não foi feito teste manual em Windows/Android.


RETORNO DE INTELIGÊNCIA — V10.3
- O endpoint /results foi adicionado à Edge Function swiri-ingest (versão 10).
- A consulta usa o token de integração ativo e limita todos os resultados ao workspace vinculado à credencial.
- Retorna até 30 registros por categoria (máximo permitido pela rota: 50): detecções, observações UEBA pseudonimizadas, incidentes e recomendações/ações propostas.
- O retorno é somente leitura. Nenhuma ação, playbook, correção, bloqueio ou alteração de ativo é executado.
- A rota de resultados não consome a cota de ingestão de eventos.
- Cada consulta é registrada em swiri_audit_events com a identidade da integração e contagem de resultados, sem registrar o conteúdo retornado.
- A consulta requer a origem publicada autorizada em SWIRI_ALLOWED_ORIGINS e credencial não revogada.

QA V10.3
- Backend SWIRI Ingest redeployado com rota /results; função ativa na versão 10.
- Validação de sintaxe e estrutura do frontend executada após edição.
- Consulta real de produção depende de token válido e workspace com dados; não foi fabricado token nem realizado acesso a dados de cliente.
