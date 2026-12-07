# Heimdall Test Compass App

Fork parcial sincronizável do exemplo **Compass**, usado no [estudo oficial de arquitetura do Flutter](https://docs.flutter.dev/app-architecture/case-study).

Este repositório será usado como aplicação de referência para desenvolver e validar um plugin de regras de arquitetura para o [Heimdall Test](https://github.com/Willian199/heimdall_test). O plugin ainda não está implementado aqui.

O recorte contém somente `compass_app/` de [`flutter/samples`](https://github.com/flutter/samples/tree/main/compass_app), com o histórico dessa pasta, mais os avisos legais e as configurações necessárias para executá-lo de forma independente. Os demais exemplos não fazem parte deste repositório. Trata-se de um repositório derivado independente, sem vínculo de fork na interface do GitHub.

## Estrutura

- `app/`: aplicativo Flutter, testes unitários, testes de widgets e testes de integração.
- `server/`: servidor Dart de demonstração para o ambiente staging.
- `docs/`: imagens do exemplo e registro da origem em [UPSTREAM.md](docs/UPSTREAM.md).

A estrutura e o código arquitetural do aplicativo foram preservados. O pacote Flutter continua se chamando `compass_app`.

## Atualizar pelo GitHub

1. Abra [Actions → Sync Compass upstream](https://github.com/Willian199/heimdall_test_compass_app/actions/workflows/sync-upstream.yml).
2. Clique em **Run workflow**, na branch `main`.
3. Se houver novidades em `flutter/samples/compass_app`, revise e faça merge do PR criado pela automação.

Nenhuma extração ou configuração local é necessária. O workflow preserva o histórico do Compass, mescla as mudanças com as adaptações deste projeto, atualiza o lockfile e executa a análise e os testes. Se já estiver atualizado, nenhum PR é aberto.

Conflitos reais de código aparecem no PR para resolução normal pelo GitHub. A automação nunca altera `main` diretamente. A branch `sync/compass-upstream` é gerenciada pela automação; faça alterações próprias em outras branches.

Use **Create a merge commit** ao incorporar atualizações. As opções de squash e rebase ficam desabilitadas neste repositório para preservar a ancestralidade necessária às próximas sincronizações.

O GitHub não oferece fork nativo de subpasta: o botão **Sync fork** exigiria incluir todo o monorepo. Este fork parcial usa o workflow acima para manter somente o Compass sincronizável pelo GitHub.

## Preparação

Use Flutter com Dart compatível com `^3.14.0-0`, como Flutter 3.50.2 / Dart 3.14.2.

Na raiz deste repositório:

```sh
flutter pub get
```

O workspace Dart contém apenas `app` e `server`; as dependências de ambos são resolvidas juntas.

## Executar com dados locais

```sh
cd app
flutter run --target lib/main_development.dart
```

Esse ambiente usa os arquivos JSON de `app/assets/` e dispensa o servidor.

## Executar com o servidor

Em um terminal:

```sh
cd server
dart run bin/compass_server.dart
```

Em outro terminal, partindo da raiz:

```sh
cd app
flutter run --target lib/main_staging.dart
```

O servidor usa a porta 8080 por padrão. O cliente usa `localhost`; em emuladores ou dispositivos físicos pode ser necessário ajustar o host em `app/lib/data/services/api/api_client.dart` e `auth_api_client.dart`.

## Verificação

Partindo da raiz:

```sh
cd app
flutter analyze
flutter test
cd ../server
dart analyze
dart test
```

Os testes de integração exigem um dispositivo compatível. Execute cada suíte separadamente, a partir de `app/`:

```sh
flutter test integration_test/app_local_data_test.dart
flutter test integration_test/app_server_data_test.dart
```

A suíte remota inicia o servidor automaticamente e depende da pasta irmã `server/`. O exemplo original orienta não executar as duas suítes juntas; veja [flutter/flutter#101031](https://github.com/flutter/flutter/issues/101031).

## Origem e licença

Código original: equipe Flutter e colaboradores de [`flutter/samples`](https://github.com/flutter/samples). O Compass foi originalmente [criado pela equipe Firebase GenKit](https://developers.googleblog.com/en/how-firebase-genkit-helped-add-ai-to-our-compass-app/).

Os arquivos [LICENSE](LICENSE), [AUTHORS](AUTHORS) e [PATENTS](PATENTS), assim como os cabeçalhos dos arquivos originais, foram preservados. Este projeto não é um produto oficial do Flutter ou do Google.