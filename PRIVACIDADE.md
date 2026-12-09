# Política de privacidade | Raven Cupons

Atualizada em 9 de dezembro de 2026. Aplica-se à versão 0.6.6 para Chrome, mantida pela RavenGarage. A extensão ajuda a encontrar, copiar e testar cupons do Mercado Livre. É independente da loja, não usa afiliação ou analytics e não conclui compras.

## O que a extensão acessa e por quê

- **Catálogo online:** ao abrir o painel com a busca habilitada ou pedir atualização, a extensão faz uma solicitação HTTPS ao [catálogo público RavenGarage](https://ravengarage.com/cupons/mercado-livre.json). A solicitação não inclui cookies de conta, credenciais, referência da página que você está visitando nem dados de checkout. A infraestrutura que entrega o catálogo recebe os metadados de rede necessários para responder à solicitação, como o endereço IP. A extensão não usa esses metadados para publicidade ou rastreamento.
- **Aba de compra autorizada:** quando você abre a extensão e aciona as funções de cupom em uma tela compatível, ela acessa temporariamente os controles relevantes e identifica a tela. No teste, compara em memória o estado do cupom, totais e contagens ou identificadores necessários para verificar se o carrinho mudou; não envia esses dados ao RavenGarage. Ela não coleta nome, CPF, endereço, credenciais, número de cartão ou outros dados do meio de pagamento.
- **Aplicar um código:** somente ao clicar em **Testar todos**, a extensão insere códigos no formulário nativo de cupons do Mercado Livre. A loja recebe os códigos da mesma forma que receberia se você os inserisse manualmente, e seu uso está sujeito às regras e à política de privacidade da loja. Alguns resgates podem ficar associados à sua conta. Parar o teste não garante que eles sejam desfeitos.
- **Dados salvos localmente:** a preferência de busca, o cache do catálogo público, a lista manual que você inserir e os resultados dos testes do dia (código, estado e horário) ficam no armazenamento local do Chrome. Os dados não são sincronizados nem enviados ao RavenGarage. O botão de copiar escreve o código escolhido no clipboard; não lê o clipboard. O diagnóstico opcional é feito localmente e só é copiado quando solicitado; não é enviado automaticamente.

## Controle e compartilhamento

Você pode pausar a busca e apagar o cache ao desconectar a fonte, limpar a lista manual salvando `[]` e remover todos os dados locais desinstalando a extensão pelo Chrome. A RavenGarage não vende os dados do usuário, não os usa para anúncios ou avaliação de crédito e não os compartilha fora das operações descritas acima.

O uso das informações recebidas das APIs do Chrome respeita a [política de dados de usuários da Chrome Web Store](https://developer.chrome.com/docs/webstore/program-policies/policies#protecting-user-privacy), incluindo os requisitos de Uso Limitado.

Dúvidas de privacidade, acesso ou exclusão: use a [página de contato da RavenGarage](https://ravengarage.com/contato). Não inclua senhas, documentos ou informações de pagamento na mensagem.
