# StreamBox (etapa 1)

Interface Android TV leve (Kotlin, Views + RecyclerView, sem Compose/Leanback).
Esta etapa traz: projeto, tema preto/roxo, tela inicial com banner e fileiras, menu lateral
e navegação completa pelo controle remoto. **Sem player ainda.** Os dados vêm de um catálogo
fictício offline (`SampleSource`).

## Compilar o APK (grátis)

**Android Studio:** abra a pasta, aguarde o Gradle sincronizar e use
*Build > Build Bundle(s)/APK(s) > Build APK(s)*.
Saída: `app/build/outputs/apk/debug/app-debug.apk`.

**GitHub Actions:** suba o projeto para um repositório e rode o workflow *Build APK*
(aba Actions). Baixe o APK em *Artifacts*. O arquivo `gradlew` precisa estar no repositório.

**Instalar na TV Box:** pendrive, ou `adb connect IP_DA_BOX` e `adb install app-debug.apk`.
Ative "fontes desconhecidas" na box.

Para um APK mais leve: `./gradlew assembleRelease`
(`app/build/outputs/apk/release/`, assinado com a chave de debug só para instalar).

## Controle remoto

| Tecla | Ação |
|---|---|
| Cima / Baixo | Navega no menu ou entre fileiras |
| Esquerda / Direita | Navega nos cards; Direita no menu vai ao conteúdo |
| Esquerda no 1º card | Volta ao menu |
| OK | Abre a seção (menu) ou o item |
| Voltar | Conteúdo -> menu -> Início -> sai |

## Fontes de conteúdo

`source/ContentSource.kt` é o contrato; `SourceManager` registra e troca fontes sem mexer nas telas.
Para plugar uma fonte autorizada, implemente `ContentSource` e registre em `StreamBoxApp`.
