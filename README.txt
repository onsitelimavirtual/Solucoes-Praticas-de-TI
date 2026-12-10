TI SUPORTE AVANÇADO — PATCH V10.3.1

Objetivo desta atualização
- Dar destaque e legibilidade ao e-mail de contato no rodapé, com link mailto clicável.
- Transformar cada item do Catálogo de Serviços em um botão acessível, responsivo e funcional.
- Encaminhar cada serviço ao módulo correspondente; quando apropriado, abrir a base de conhecimento ou a biblioteca de soluções já filtrada pelo tema.
- Atualizar o cache do PWA para evitar que o navegador mantenha a interface anterior.

Arquivos do pacote
- index.html: interface atualizada.
- sw.js: service worker com cache V10.3.1.

Publicação
1. Faça backup dos arquivos atuais.
2. Substitua index.html e sw.js pelos arquivos deste pacote.
3. Preserve os demais recursos já existentes no projeto: manifest.webmanifest, logos, ícones e coletor_windows_v10_2.ps1.
4. Publique no mesmo diretório/origem.
5. No celular, feche as abas instaladas, abra novamente o site e, se necessário, limpe os dados/cache do site para forçar a atualização do PWA.

Destinos do Catálogo
- Acesso e senha → Base de conhecimento (busca por senha).
- Internet e rede → módulo Internet.
- Impressão → Biblioteca de soluções (filtro impressora).
- Desempenho → Análise de gargalos.
- Backup → Base de conhecimento (busca por backup).
- Segurança → módulo Segurança.
- Periféricos → Biblioteca de soluções (filtro som/áudio).
- Aquisição → Consultor de computador.
- Inventário → Importação do coletor Windows.

QA executado no pacote
- Verificação sintática JavaScript do script principal e do service worker.
- Verificação de parsing HTML e IDs duplicados.
- Verificação estática de nove rotas de catálogo e dos elementos de contato.
- Não foi possível executar teste de toque em aparelho real nem validar publicação no domínio do usuário nesta etapa.

Observação
Este é um pacote de atualização dos dois arquivos indicados, não um espelho integral de todos os recursos estáticos do site. Preserve os demais arquivos já publicados.
