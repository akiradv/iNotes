# 🎵 iNotes

Um bloco de notas nostálgico inspirado no visual dos iPods de 2007.

O iNotes é um aplicativo minimalista para anotações rápidas, com interface retrô baseada no design clássico dos antigos iPods. Ideal para quem busca praticidade com um toque de nostalgia.

## Funcionalidades

- Criar, salvar e listar anotações diretamente no computador
- Exportar notas como `.TXT` ou `.PDF`
- Importar arquivos externos para edição
- Tema claro/escuro e tamanho de fonte personalizáveis
- Salvamento automático das preferências do usuário
- Aba de configurações com visualização em tempo real

## Comparativo de versões

Versão 1 vs. Versão 2:

<div align="center">
  <img src="https://github.com/akiradv/iNotes/blob/main/assets/v1.png" alt="Versão 1" width="300"/>
  <img src="https://github.com/akiradv/iNotes/blob/main/assets/v2.jpg" alt="Versão 2" width="300"/>
</div>

## Como usar

1. Acesse a aba de [releases](https://github.com/akiradv/iNotes/releases) e baixe a última versão.
2. Execute o aplicativo e crie suas anotações.

Nenhuma instalação adicional é necessária além do Windows.

## Versão atual — `v0.0.3.3`

- Interface renovada com transições suaves
- Tema escuro aprimorado com contraste elevado
- Aba de configurações com personalização de tema e fonte
- Exportação e importação de arquivos
- Salvamento automático das preferências do usuário
- Otimizações de desempenho e animações mais leves

## Tecnologias

- **C#**
- **WPF (Windows Presentation Foundation)**
- **PdfSharp-wpf**

## Para desenvolvedores

Pré-requisito: [.NET 9 SDK](https://dot.net/).

```bash
dotnet build src/Notes.sln
dotnet run --project src/Notes.csproj
```

As pastas `bin/` e `obj/` não são versionadas. Os executáveis ficam disponíveis apenas na aba de releases.

## Licença

MIT. Veja [LICENSE](LICENSE).

Feito por [AkiraDev](https://github.com/akiradv).