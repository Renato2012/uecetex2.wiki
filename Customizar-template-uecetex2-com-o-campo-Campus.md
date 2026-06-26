Patch para inclusão do campo **Campus** no template LaTeX **ueceTeX2**, mantendo o núcleo do template original intacto.

## 🛠️ Alterações Implementadas
* **Capa:** Inclusão automática da macro `\MakeUppercase{\imprimircampus}` abaixo do Centro.
* **Preâmbulo:** Ajuste do texto de graduação para incluir a expressão `do \imprimircampus`.

## 🚀 Como Instalar e Usar

### 1. Arquivo de Patch
Garanta que o código do patch está salvo em:
📁 [lib/uecetex2-campus-patch.sty](https://github.com/Renato2012/uecetex2/wiki/Customizar-template-uecetex2-com-o-campo-Campus#-c%C3%B3digo-do-patch-uecetex2-campus-patchsty)

### 2. Ativação no Preâmbulo
No arquivo `preambulo.tex`, adicione a linha do patch **imediatamente após** o template original:
```latex
\usepackage{lib/uecetex2} % Biblioteca com as normas da UECE para trabalhos acadêmicos.
\usepackage{lib/uecetex2-campus-patch} % NEW @Renato: Carrega o seu patch com o campo campus.
```

### 3. Declaração no Documento
No arquivo principal `documento.tex`, adicione a nova macro **imediatamente após** o campo `\centro{}`:
```latex
\centro{Nome do Centro}
\campus{Campus Avançado de Mombaça} % NEW @Renato: Adiciona o campus.
```

## 💻 Código do patch (`uecetex2-campus-patch.sty`)
```latex
\NeedsTeXFormat{LaTeX2e}
\ProvidesPackage{uecetex2-campus-patch}[2026/06/25 Patch para adicionar o campo Campus no ueceTeX2]

% 1. Declaração das novas variáveis
\newcommand{\campus}[1]{\def\imprimircampus{#1}}

% Inicializa o campo como vazio por padrão para não quebrar o documento
\campus{}

% 2. Sobrescrita completa da Capa do TCC para incluir o Campus de forma limpa
\renewcommand{\imprimircapatcc}[2]{%
	\begin{capa}%
		% Todos os elementos da capa devem estar centralizados
		\center
		% Todos os elementos da capa devem estar em negrito
		\bfseries

		\includegraphics[scale=0.12]{lib/logo-uece} \\
		\vspace{0.1cm}
		\MakeUppercase{\imprimiries} \\
		\MakeUppercase{\imprimircentro} \\
		\MakeUppercase{\imprimircampus} \\ % Inclusão do novo campo isolado no patch
		\MakeUppercase{Curso de #1 em #2} \\

		\vspace{\onelineskip}

		\MakeUppercase{\imprimirautor}
		
		\vspace{5cm}
		
		\MakeUppercase{\imprimirtitulo}
		
		\vfill
		\normalsize\MakeUppercase\imprimirlocal\par	
		\normalsize\imprimirdata
	\end{capa}	
}

% 3. Sobrescrita do preâmbulo para incluir o campus de forma dinâmica
\renewcommand{\preambulotccgraduacao}{%
	Trabalho de Conclusão de Curso apresentado ao Curso de Graduação em \imprimirgraduacaoem\ do \imprimircampus\ da \imprimircentro\ da \imprimiries, como requisito parcial à obtenção do grau de \imprimirhabilitacao\ em \imprimirgraduacaoem. \\%
}

```
