# V60 Brew
PWA estático, sem dependências, para preparar café na V60. Configurações locais e cronômetro de extração.

## Publicar no GitHub Pages
1. Crie um repositório público chamado `v60-brew`.
2. Envie os arquivos desta pasta para a raiz da branch `main` (não envie o ZIP).
3. Em Settings → Pages, selecione Deploy from a branch, `main` e `/ (root)`, e salve.
4. Abra o endereço informado pelo GitHub Pages quando o deploy concluir.
5. No iPhone, abra no Safari, toque em Compartilhar → Adicionar à Tela de Início.

## Uso
Configure a receita e inicie o cronômetro junto com a pré-infusão. Os horários são acumulados, e a água da balança também. Toque em Finalizar extração após o escoamento. Zerar permite editar novamente. A estimativa é orientativa; doses muito altas ou baixas podem exigir ajustes. O app aceita 5–60 g, respeite a capacidade do seu coador.

O aplicativo armazena preferências no dispositivo. O funcionamento offline requer uma primeira visita online bem-sucedida com service worker disponível. O cronômetro acompanha o tempo real enquanto o app permanece aberto, inclusive ao retornar de segundo plano, mas não envia notificações em segundo plano e não persiste uma extração após fechar/recarregar a página. A manutenção da tela ligada depende do suporte do navegador. Nenhum dado é enviado a um servidor pelo aplicativo.
