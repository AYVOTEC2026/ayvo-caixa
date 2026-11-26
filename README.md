# AYVO Caixa (Windows)

Serviço local do caixa do **AYVO PDV**: imprime o cupom na impressora térmica, lê a balança e emite a NFC-e com o certificado da loja.

Este repositório só distribui o instalador. O código fica no repositório privado do PDV.

## Instalar

1. Baixe o arquivo `ayvo-caixa-windows.zip` da [versão mais recente](https://github.com/AYVOTEC2026/ayvo-caixa/releases/latest).
2. Clique com o botão direito no arquivo e escolha **Extrair tudo**.
3. Abra a pasta e dê dois cliques em **instalar.cmd**. Se aparecer o aviso azul do Windows, clique em **Mais informações** e depois em **Executar assim mesmo**.
4. Responda às perguntas: endereço do PDV, impressora e balança.
5. No fim, anote a **chave do serviço local** e cole em **Gestão → Dispositivos** no PDV.

A instalação precisa de internet. Para atualizar, rode o instalador de novo: a configuração é mantida.
