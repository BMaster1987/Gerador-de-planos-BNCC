[README_Gerador_Planos_Aula_BNCC.md](https://github.com/user-attachments/files/27319878/README_Gerador_Planos_Aula_BNCC.md)
# Gerador de Planos de Aula BNCC

Aplicativo em HTML para gerar planos de aula **bimestrais** e **anuais**, com preenchimento orientado pela **BNCC** e por organizadores curriculares complementares, mantendo o layout dos modelos institucionais usados como referência.

O projeto foi pensado para uso escolar, permitindo que o professor selecione etapa, série, componente curricular, bimestre e habilidades, gerando ao final um plano editável em **DOCX** ou uma versão em **PDF**.

---

## 1. Objetivo do aplicativo

O Gerador de Planos de Aula BNCC tem como objetivo facilitar a criação de planos de aula padronizados, reduzindo o trabalho manual de copiar habilidades, objetos de conhecimento, metodologias e avaliações.

Ele permite:

- gerar plano **bimestral**;
- gerar plano **anual**;
- selecionar **Ensino Fundamental** ou **Ensino Médio**;
- escolher componente curricular;
- buscar habilidades por ano/série e bimestre;
- acumular habilidades de séries diferentes no mesmo plano;
- editar o texto diretamente na prévia;
- aplicar formatações básicas;
- exportar para **DOCX** ou **PDF**.

---

## 2. Base curricular utilizada

O aplicativo utiliza como referência principal a **BNCC**.

Além da BNCC, o projeto também permite incluir componentes que não aparecem diretamente como disciplina autônoma na BNCC, desde que haja documentos curriculares complementares.

Nesta versão, foi acrescentado o componente **Espanhol**, estruturado a partir de documentos de Educação Bilíngue/IFA enviados como referência.

### Organização geral

| Etapa | Organização adotada |
|---|---|
| Ensino Fundamental | Habilidades organizadas por ano escolar e componente curricular. |
| Ensino Médio | Habilidades organizadas por área/componente, com distribuição pedagógica sugerida por série e bimestre. |
| Espanhol | Organizado por Ensino Fundamental e Ensino Médio com base nos documentos curriculares bilíngues enviados. |

---

## 3. Importante sobre o Ensino Médio

Na BNCC, as habilidades do Ensino Médio normalmente aparecem com códigos como:

```text
EM13MAT101
EM13LGG101
EM13CNT101
EM13CHS101
```

O trecho `EM13` indica que a habilidade pertence ao **Ensino Médio como um todo**, não necessariamente a uma série específica.

Por isso, o aplicativo usa uma **distribuição pedagógica sugerida** para organizar as habilidades em:

- 1ª série;
- 2ª série;
- 3ª série;
- 1º, 2º, 3º e 4º bimestres.

Essa distribuição serve para facilitar o planejamento escolar, mas pode ser modificada pelo professor conforme o currículo da escola, rede ou secretaria.

---

## 4. Componentes disponíveis

A lista pode ser ampliada conforme novos bancos curriculares forem adicionados.

### Ensino Fundamental

- Língua Portuguesa;
- Arte;
- Educação Física;
- Língua Inglesa;
- Matemática;
- Ciências;
- Geografia;
- História;
- Ensino Religioso;
- Espanhol.

### Ensino Médio

- Linguagens e suas Tecnologias;
- Língua Portuguesa;
- Matemática e suas Tecnologias;
- Ciências da Natureza e suas Tecnologias;
- Ciências Humanas e Sociais Aplicadas;
- Espanhol.

---

## 5. Como abrir o aplicativo

1. Baixe ou clone este repositório.
2. Localize o arquivo principal do aplicativo, por exemplo:

```text
gerador_planos_bncc.html
```

3. Dê dois cliques no arquivo para abrir no navegador.
4. Recomenda-se usar navegadores atualizados, como:
   - Google Chrome;
   - Microsoft Edge;
   - Opera;
   - Firefox.

O aplicativo foi feito para funcionar como uma ferramenta simples em navegador, sem necessidade de instalação complexa.

---

## 6. Como usar

### Passo 1 — Escolher o tipo de plano

Selecione uma das opções:

- **Plano Bimestral**;
- **Plano Anual**.

No plano bimestral, o aplicativo monta o documento para um bimestre específico.

No plano anual, ele organiza os conteúdos ao longo dos quatro bimestres.

---

### Passo 2 — Preencher os dados do professor e da turma

Preencha os campos básicos:

- nome do professor;
- turma;
- turno;
- ano vigente;
- bimestre, quando o plano for bimestral.

A escola já vem preenchida conforme o modelo usado como referência.

---

### Passo 3 — Escolher a etapa

Escolha:

- Ensino Fundamental;
- Ensino Médio.

A etapa controla quais anos/séries e componentes curriculares aparecerão.

---

### Passo 4 — Escolher o ano/série do plano

Este campo define o que aparecerá no cabeçalho do documento final.

Exemplo:

```text
Ano escolar: 3ª série
```

ou

```text
Ano escolar: 8º ano
```

---

### Passo 5 — Escolher o componente curricular

Selecione a matéria/componente curricular.

Exemplos:

- Matemática;
- Ciências;
- Língua Portuguesa;
- Espanhol;
- Ciências Humanas e Sociais Aplicadas.

---

### Passo 6 — Buscar habilidades da BNCC ou do banco curricular

O aplicativo possui dois conceitos importantes:

#### Ano/Série do plano

É a série que aparece no documento final.

#### Ano/Série para buscar habilidades

É a série usada para localizar habilidades e conteúdos no banco curricular.

Isso permite montar um plano do 3º ano, por exemplo, usando também habilidades do 1º e do 2º ano.

---

## 7. Como misturar habilidades de séries diferentes

O aplicativo permite acumular habilidades.

Exemplo:

1. Defina o plano como **3ª série**.
2. Escolha o componente **Matemática**.
3. Em “Ano/Série para buscar”, escolha **1ª série**.
4. Clique em **Sugerir pela BNCC** ou selecione manualmente as habilidades desejadas.
5. Depois troque para **2ª série**.
6. Adicione novas habilidades.
7. Depois troque para **3ª série**.
8. Adicione outras habilidades.
9. Gere o plano final.

As habilidades selecionadas vão sendo acumuladas até que o usuário clique em **Limpar seleção**.

---

## 8. Botão “Sugerir pela BNCC”

O botão **Sugerir pela BNCC** adiciona automaticamente habilidades e conteúdos relacionados à etapa, série, bimestre e componente curricular selecionados.

Ele não deve apagar a seleção anterior.

Isso permite que o professor faça uma construção progressiva do plano.

---

## 9. Quantidade de itens BNCC para o plano

O campo **Qtd. itens BNCC para o plano** define quantos itens o aplicativo tentará sugerir automaticamente.

Exemplo:

```text
Qtd. itens BNCC para o plano: 6
```

Nesse caso, o aplicativo tentará sugerir até 6 habilidades/conteúdos relacionados aos filtros escolhidos.

Esse número não significa quantidade de questões, aulas ou atividades. Ele representa apenas a quantidade de itens curriculares sugeridos.

---

## 10. Prévia do documento

Após selecionar os dados e habilidades, clique para gerar/atualizar a prévia.

A prévia mostra o documento em formato semelhante ao plano final.

Nela é possível:

- conferir o cabeçalho;
- revisar competências;
- revisar unidades temáticas/eixos/práticas de linguagem;
- revisar habilidades;
- revisar objetos de conhecimento;
- revisar procedimentos metodológicos;
- revisar avaliação;
- editar textos diretamente.

---

## 11. Zoom da prévia

A prévia possui controle de zoom com opções como:

- 70%;
- 100%;
- 130%;
- 160%;
- 190%;
- 200%.

Use esse recurso para visualizar melhor o documento antes da exportação.

---

## 12. Formatação básica

O aplicativo possui botões básicos de formatação para ajustes simples na prévia:

- negrito;
- itálico;
- sublinhado;
- alinhamento à esquerda;
- centralização;
- justificação;
- escolha de fonte;
- tamanho da fonte;
- espaçamento;
- ajuste de tabela/células.

A fonte padrão sugerida é compatível com práticas comuns de trabalhos escolares e acadêmicos, como **Times New Roman** ou **Arial**.

O professor pode alterar a formatação depois no Word ou editor de texto, se desejar.

---

## 13. Exportação para DOCX

A opção **Gerar DOCX** cria um arquivo editável para abrir no Word, LibreOffice Writer, OnlyOffice ou editor compatível.

Use DOCX quando quiser:

- editar depois;
- corrigir manualmente;
- ajustar margens;
- enviar para coordenação;
- arquivar o plano em formato editável.

---

## 14. Exportação para PDF

A opção **Gerar PDF** permite salvar ou imprimir o plano.

Dependendo do navegador, o fluxo pode ser:

1. clicar em **Gerar PDF**;
2. abrir a tela de impressão;
3. escolher **Salvar como PDF**;
4. confirmar.

Use PDF quando quiser um arquivo final para envio ou impressão.

---

## 15. Campos preenchidos automaticamente

O aplicativo preenche automaticamente, quando há dados disponíveis:

- competências;
- unidade temática/eixo/prática de linguagem;
- habilidades;
- objetos de conhecimento;
- procedimentos metodológicos;
- avaliação.

Todos esses campos podem ser revisados e editados pelo professor.

---

## 16. Espanhol no aplicativo

A disciplina **Espanhol** foi adicionada como componente curricular complementar.

Como Espanhol não aparece na BNCC como componente autônomo obrigatório para todas as etapas, a estrutura foi criada a partir dos documentos curriculares de Educação Bilíngue/IFA fornecidos.

### Ensino Fundamental

O Espanhol foi organizado como língua adicional dentro da proposta bilíngue, considerando práticas como:

- oralidade;
- leitura;
- escrita;
- conhecimentos linguísticos;
- dimensão intercultural.

### Ensino Médio

O Espanhol foi organizado por série e bimestre com base nos materiais de IFA Integral Bilíngue.

Nesta versão, constam:

- 1ª série: 1º, 2º, 3º e 4º bimestres;
- 2ª série: 1º, 2º, 3º e 4º bimestres;
- 3ª série: 1º e 2º bimestres.

Os arquivos do 3º e 4º bimestres da 3ª série ainda não foram incluídos porque não estavam disponíveis no conjunto enviado.

---

## 17. Organização sugerida do repositório

Sugestão de estrutura para o GitHub:

```text
gerador-planos-aula-bncc/
│
├── README.md
├── gerador_planos_bncc.html
├── dados/
│   ├── bncc_base.json
│   ├── espanhol_bilingue.json
│   └── distribuicao_ensino_medio.json
│
├── modelos/
│   ├── modelo_bimestral.docx
│   └── modelo_anual.docx
│
├── docs/
│   ├── manual_usuario.md
│   └── fontes_curriculares.md
│
└── exemplos/
    ├── plano_bimestral_exemplo.pdf
    └── plano_anual_exemplo.pdf
```

Caso o projeto esteja em arquivo HTML único, a pasta `dados/` pode ser omitida, pois os dados estarão embutidos no próprio HTML.

---

## 18. Recomendações de uso

Antes de entregar o plano final:

1. revise se a série está correta;
2. revise se o componente curricular está correto;
3. confira se as habilidades selecionadas fazem sentido para o bimestre;
4. ajuste os procedimentos metodológicos à realidade da turma;
5. adapte a avaliação conforme os instrumentos usados pela escola;
6. gere o DOCX para manter uma versão editável;
7. gere o PDF apenas quando o plano estiver finalizado.

---

## 19. Limitações conhecidas

- A BNCC do Ensino Médio não separa oficialmente todas as habilidades por série; a separação por 1ª, 2ª e 3ª série é uma distribuição pedagógica sugerida.
- A qualidade do plano depende da revisão final do professor.
- Alguns componentes complementares, como Espanhol, dependem de documentos curriculares externos à BNCC.
- O 3º e o 4º bimestres da 3ª série do Ensino Médio em Espanhol ainda precisam ser adicionados quando os documentos forem disponibilizados.
- A exportação em PDF pode variar conforme o navegador utilizado.

---

## 20. Possíveis melhorias futuras

- Adicionar novos componentes complementares.
- Criar um editor interno mais avançado para tabelas.
- Permitir salvar planos no navegador.
- Permitir importar/exportar bancos curriculares em JSON.
- Criar filtros por unidade temática, objeto de conhecimento e habilidade.
- Adicionar banco de metodologias por componente curricular.
- Adicionar banco de instrumentos avaliativos.
- Criar modo escola, com cabeçalho e dados institucionais configuráveis.
- Criar versão com login e armazenamento online.

---

## 21. Licença

Defina aqui a licença do projeto antes de publicar no GitHub.

Sugestões comuns:

- MIT, para permitir uso e modificação com poucas restrições;
- GPL, para exigir que versões modificadas também sejam abertas;
- uso privado/institucional, caso o projeto seja restrito à escola ou rede.

---

## 22. Autor

Projeto desenvolvido para apoiar a elaboração de planos de aula bimestrais e anuais com base na BNCC e em organizadores curriculares complementares.

