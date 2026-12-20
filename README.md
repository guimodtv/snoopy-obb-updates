# SNOOPY OBB — distribuição pública

Este repositório hospeda a configuração e os pacotes públicos do SNOOPY OBB. A versão iOS 1.1.4 (build 13) baixa o pacote disponível da Função 1 ao abrir o painel, mas não aplica o patch durante o download.

## Como funciona a versão 1.1.4

- O app consulta `config.json` ao abrir e conserva a última configuração válida para uso offline.
- A Função 1 baixa e importa o `.3105` para a biblioteca do app. O usuário precisa ligar o switch para aplicar o patch.
- Ao desligar o switch, o app restaura os arquivos originais. Se detectar alterações nos arquivos-alvo, pede confirmação antes da restauração.
- As Funções 2, 3 e 4 continuam indisponíveis até que seus pacotes sejam fornecidos e integrados.
- O app não baixa IPA nem ZIP de código-fonte. Para instalar uma versão nova, baixe a IPA manualmente na página de Releases e use o mesmo método de sideload/assinatura usado na instalação original.

## Configuração do pacote

A versão 1.1.4 lê `schema_version` e `function_package_urls`. Os estados remotos `functions`, os metadados `version` e `build_number`, e os endereços antigos `ipa_url` e `zip_url` não controlam os switches nem iniciam downloads de IPA ou ZIP nesta versão.

Para atualizar o pacote da Função 1 sem gerar outra IPA:

1. Publique o pacote `.3105` em uma nova release do GitHub com o nome `HSPEITOSNOOPYOBB.3105`.
2. Mantenha em `config.json` a URL estável `https://github.com/guimodtv/snoopy-obb-updates/releases/latest/download/HSPEITOSNOOPYOBB.3105` em `function_package_urls.function1`.
3. Na próxima abertura com internet, o app baixa e importa o pacote; a aplicação continua dependendo do switch local.

O importador atual aceita atualização do mesmo pacote quando o UUID permanece igual. Um pacote com UUID diferente é tratado como conflito e não substitui automaticamente o pacote existente.

O formato usado pelo app é:

```json
{
  "schema_version": 1,
  "function_package_urls": {
    "function1": "https://github.com/guimodtv/snoopy-obb-updates/releases/latest/download/HSPEITOSNOOPYOBB.3105"
  }
}
```

## IPA e instalação manual

A [release SNOOPY OBB 1.1.4 (build 13)](https://github.com/guimodtv/snoopy-obb-updates/releases/tag/v1.1.4) contém a IPA unsigned. Como ela não inclui assinatura nem perfil de provisionamento, a instalação exige um método de sideload/assinatura compatível com o aparelho. O app não instala a IPA por conta própria.

Não publique chaves, certificados ou credenciais neste repositório público.
