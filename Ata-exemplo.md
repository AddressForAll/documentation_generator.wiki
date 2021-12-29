Ver original em http://addressforall.org/urn:lex::ata.ag:2021

```sh
prince ata0.html
pdftk ata0.pdf cat 2-end output ata.pdf
```
## ata.html

```html
<!DOCTYPE html>
<html lang="pt-BR"><head>
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<title>ATA DE ASSEMBLEIA - Documentos Oficiais AddressForAll de 2021</title>
	<style type="text/css">
/**
 * Layout do Documento Oficial, mídia para impressão e PDF.
 * Contexto "@media print".
 */
@page {
  size:   A4 portrait;
  	  font-size: 5pt;

  color: cmyk(0%, 0%, 0%, 75%);
  padding-bottom: 3mm;
  border-top: none;
  @bottom-left { content: none; }
  @bottom-center { content: none; }
  @bottom-right { content: none; }
 }
 @page:right {
   margin: 1.0cm 1.0cm 1.2cm 1.5cm;
 }
 @page:left {
   margin: 1.0cm 1.5cm 1.2cm 1.0cm;
 }

@page main {
  size:   A4 portrait;
    	  font-size: 5pt;

  color: cmyk(0%, 0%, 0%, 75%);
  padding-bottom: 3mm;
  
  @bottom-center {
    vertical-align: top;
    font-size: 8pt;
    border-top: thin solid cmyk(0%, 0%, 0%, 75%);
    padding-top: 1mm;
  }

  @bottom-left {
    vertical-align: top;
    font-size: 8pt;
    border-top: thin solid cmyk(0%, 0%, 0%, 75%);
    padding-top: 1mm;
  }

  @bottom-right {
    vertical-align: top;
    padding-top: 1mm;
    font-size: 8pt;
    border-top: thin solid cmyk(0%, 0%, 0%, 75%);
  }
}

@page main:right {
  margin: 1.0cm 1.0cm 1.2cm 1.5cm;
  
  @bottom-right {
    font-size: 9.5pt;
    content: counter(page);
    font-weight: bold;
    text-align: right;
  }
  @bottom-left {
    content: "\0000a0 AtaAG \0000a0"; /* content nbsp = \00a0 */
  }
}

@page main:left {
  margin: 1.0cm 1.5cm 1.2cm 1.0cm;
  @bottom-left {
    font-size: 9.5pt;
    content: counter(page);
    font-weight: bold;
    text-align: left;
  }
  @bottom-right {
    content: string(h1title);
  }
}

#AtaAG {counter-reset: page 1;}

/* #  #  #  #  #  #  #  #  # #  # */

ol, ul, li {
    margin: 0;
    border: 0;
    font-size: 100%;
    font: inherit;
	vertical-align: baseline;
}
ol, ul{
	padding: 0 6pt;
}
li {
	padding: 0 0 0 4pt;
}


/* #  #  #  #  #  #  #  #  # #  # */
/* #      GERAL                   */

article:not([class]), article.carta, article.clausulado {
  page: main;
}

body {
  text-align: justify;
  hyphens: auto;
  hyphenate-before: 4;
  hyphenate-after: 3;
  prince-linebreak-magic: none; /* important! */
}

h1, h2, h3, summary, nav   {
  hyphens: none;
}

article, section.anexo {
  page-break-after: always;
}

h1 {
  text-align: left;
  font-variant: small-caps;
}

article main > section h1,
#AtaAG-anexo1 > h1 {
    string-set: h1title content();
}

/* #  #  #  #  #  #  #  #  # #  # */
/* UTIL                           */

span.npages {  /* para abertura e finalização */
  content: counter(pages);
}

._justStop { text-align:left; }
	
	
/* = = = = = = = = = = = = = = */
	
	header {
		text-align: center;
		padding-bottom: 8pt;
	}
	header p {
		font-size: 70%;
	}
	h1, h2 {
		font-family: Verdana;
	}
	h1 {
		font-size: 140%;
	}
	h2 {
		font-size: 120%;
	}
	
	/* ===== */
	
	dl { padding-left: 1em; }

	nav {
	  width: 60%;
	  margin: 0 auto;
	  padding-left: 5em;
	  padding-bottom: 1em;
	  border-collapse: collapse;
	  border-top: 2px dashed #ddd;
	  border-bottom: 2px dashed #ddd;
	}	
	
	abbr, dfn {font-weight:bold; font-style: normal;}
	address {font-style:italic; }
	
/* #  #  #  #  #  #  #  #  # #  # */
/* ATA                           */
	



/* #  #  #  #  #  #  #  #  # #  # */
/* DOC AtaAG                   */
	
	
	#AtaAG main {
	  counter-reset: item;
	}
	#AtaAG main section h1:before {
	  counter-increment: item;
	  content: counter(item) ". ";
	}



	
	#AtaAG nav p.navTit { text-align:center; }
	
	#AtaAG nav p:not(.navTit){
	  margin:0;
	  text-align:left;
	  font-size: 100%;
	}
	#AtaAG nav p:not(.navTit) + p {
	  margin-top:4pt;
	}
	
	#AtaAG footer {
	  margin-top: 6em;
	}

	
	p.toRight {text-align:right;}
	
	/* ===== */

	article.carta {
		padding: 1.5em;
		border:  1px solid #888;
		margin: 0.5em;
	}
	article.carta footer {
		padding-top: 1em;
	}
	
	table.assign {
	  /*width: 80%; */
      margin: 0 auto; /* = center */
      margin-top: 5em;
      margin-bottom: 1em;
	  border-collapse: collapse;
	  border-top: 2px dashed #ddd;
	  border-bottom: 2px dashed #ddd;
	}
	table.assign caption {
		font-size:80%;
		color: #555;
	}
	table.assign tr {
		line-height: 150%;
	}
	table.assign tr + tr td {
	   padding-top: 1em;
	}
	table.assign tr td:nth-child(2) {
	   text-align:right;
		font-family:monospace;
		font-size:80%;	   
	}
	p.assign {
		padding: 3em 1em 1em 1em;
		line-height: 150%;
		font-size:90%;		
	}
	.assign span.aname, table.assign td.aname {
		font-style:italic;
		font-size:110%;		
	}
	.assign span.acod {
		font-family:monospace;
		font-size:90%;	
	}
	
/* #  #  #  #  #  #  #  #  # #  # */
/*  TAB TITULOS E INTEGRIDADE     */

	footer, 
	aside, 
	table.integrityProof {  page-break-inside: avoid; }
	
	table.integrityProof td p {padding:0; margin:0}
	table.pVertSpace td p + p   {margin-top:0.4em !important;}

	table.integrityProof td code span,
    code[itemprop=identifier] span,
    code.smallCode span {
	  font-weight: bold; font-size:115%;
	}
	
	table caption {text-align:center;}

	table.integrityProof {
	  /*table-layout: fixed;*/
	  border-collapse: collapse;
      margin-left:auto; /* center */
	  margin-right:auto; 
	}
	
	table.integrityProof td,
	table.integrityProof th {
	  border: 1px solid #ddd;
	  padding: 8px;
	}
	table.integrityProof code,
	article.carta code a,
	code.smallCode {
		  font-size: 72%;
	}
	
	.carta nav li {
	  text-indent: -5em;
	}
	
	header h1 {text-align:center;}

	
	.stdItemization ol,
	.stdItemization ul {
		padding: 0 8pt;
		list-style-position: inside;
	}
    .stdItemization li {    text-indent: -0.6em; }
	#colecao1apresent aside {
		margin-top: 1em;
		padding: 0.2em;
		color:#555;
	    border: 2px dashed #ddd;
	}
	
	td.toLeft {text-align: left;} 
	
    img {
		width:35%;
	}

	a[rel=external], 
	a[rel=external]:link, 
	a[rel=external]:visited {
	  color:#070;
	  outline: none;
	  text-decoration: none;
	}
	a[rel=external]:hover {
	  color:blue;
	}
	
	/* ===== */


	section.anexo div.twoColumns { columns:2; column-gap: 2em; }
	section.anexo p code { font-size: 85%; }
    section.tabResumo {
		page-break-before: always;
    }
    section.tabResumo table img {
		width:4em;
	}
    section.tabResumo li {
		padding-bottom: 0.5em;
    }

	#AtaAG-anexo1 section.figs img {
		width:80%;
		padding-top: 1.5em;
		padding-bottom: 1.5em;
		/*display:block; */
	}
	#AtaAG-anexo1 section.figs td:first-child  {
        padding-left: 2em;
        padding-right: 0.5em;
	}
	#AtaAG-anexo1 section.figs td  {
	    vertical-align: center;
	}
	#AtaAG-anexo1 section.figs td:nth-child(2)  {
		text-align: center;
	}
	@media (min-width:800px) {
	  #AtaAG-anexo1 section.figs img {
		width:400px;
		padding-top: 2.5em;
		padding-bottom: 2.5em;
	  }
	  #AtaAG-anexo1 section.figs td:first-child  {
		 padding-left: 4em;
	  }
	} /* \media */
	
	/* ===== */
	/* ===== */

	body, article {
		font-family: "Times New Roman";
		margin: 0;
	}

	@media screen {
	
		body, article {
			font-size: 13pt;
			padding: 8pt;
		}
		body { padding-bottom: 3em; }
		
		.onlyPrint { display: none; }		
    } /* \screen */
	
	@media print {
	
	  body, article {
			font-size: 10pt;
			padding-left: 3pt;
	  }
	  abbr {text-decoration: none;}
	  
	  .onlyScreen { display: none; }
	
	  img {
		/*width:40%; */
		height: auto;
		prince-image-resolution: 320dpi;
	  }

	} /* \print */
	</style>
</head>

<!-- # # # # # # # # #  -->


<body lang="pt-br">

<p style="page-break-after: always" class="onlyPrint">NADA</p>


<article id="AtaAG" class="clausulado" itemscope="1" itemtype="http://schema.org/DigitalDocument">

<main id="ata-ag">

<header>
  <h3 itemprop="alternativeHeadline">Instituto de Tecnologias Geo-Sociais AddressForAll</h3>
  <p><code>CNPJ 37.997.382/0001-80</code></p>
  <h1 itemprop="name"><span itemprop="keywords">Ata</span> de Assembleia Geral Ordinária</h1>
  <p><code itemprop="identifier">urn:lex:br;sp;sao.paulo:associacao;dns-addressforall.org:<span>ata.ag:2020-12-27</span>~html</code></p>
  
  <!--nav>
    <p class="navTit">SUMÁRIO:</p>
	<p><a href="#sec0">(introdução)</a></p>
	<p><a href="#sec1">Aprovação das contas do exercício 2020</a></p>
	<p><a href="#sec2">Balanço do adiantamento do projeto AddressForAll</a></p>
	<p><a href="#sec3">Balanço do adiantamento do projeto Primeira Infância</a></p>
	<p><a href="#sec4">Confirmação dos membros da diretoria</a></p>
  </nav -->
</header>


<section id="sec0" class="stdItemization">

<p>No dia 27 de dezembro de 2021, às 10 horas, instalou-se na sala de reunião da <span itemprop="address">Avenida&nbsp;Paulista&nbsp;171, 4º&nbsp;andar  CEP&nbsp;01311-904, São Paulo, SP</span>, a assembleia geral do INSTITUTO DE TECNOLOGIAS GEO-SOCIAIS AddressForAll denominado também apenas por AddresForAll. A assembleia aconteceu também em ambiente virtual Zoom. A assembleia foi aberta contando com a presença dos associados fundadores: Thierry Alain Jean, francês, casado, administrador de empresas, portador do RNE V113235U (emitido por CGPI/DIREX/DPF) e do CPF 116.838.238-69, residente e domiciliado . Rua Alves Guimarães, 980, Apto 74, Pinheiros, São Paulo/SP, CEP 05410-001, filho de Yves Robert JEAN e Anne-Marie JEAN,
endereço eletrônico <code>thierry@addressforall.org</code>; e Filipe Rocha Silva, brasileiro, solteiro empresário, portador da cédula de identidade RG 46.923.108-7 SSP/SP inscrito no CPF 365.610.158-27 residente domiciliado. Rua Bernardo Prianti, 103, São José dos Campos, SP, CEP 12213-550, filho de Juarez Alves da SILVA e Rosangela da ROCHA SILVA, endereço eletrônico <code>filipe@addressforall.org</code>.</p>
<p>Os membros presentes escolheram, por aclamação, para presidir os trabalhos Thierry Alain Jean, e para secretariar Filipe Rocha Silva, brasileiro. O presidente declarou abertos os trabalhos e apresentou a pauta de reunião, contendo os seguintes
assuntos:</p>

<ol id="assuntos">
  <li>Aprovação das contas do exercício 2020;</li>
  <li>Balanço do adiantamento do projeto AddressForAll;</li>
  <li>Balanço do adiantamento do projeto Primeira Infância;</li>
  <li>Confirmação dos membros da diretoria.</li>    
</ol>
</section>


<section id="sec1">
<h1>Aprovação das contas do exercício 2020</h1>

<p>As contas verificadas pelo contador Sr Raul Torres, foram apresentadas e explicadas para os presentes e as contas do exercício de 2020 foram aprovadas por unanimidade.</p>
</section>


<section id="sec2">
<h1>Balanço do adiantamento do projeto AddressForAll</h1>
<p>Thierry Jean, que lidera este projeto, explicou que o projeto AddressForAll cresceu tanto em arrecadação como em operação. Dois novos patrocinadores, Microsoft Inc USA e TomTom (Holanda) apoiaram as iniciativas que se estenderam para Colômbia, Venezuela, Equador, Peru, Chile e Argentina, além do Brasil. No Brasil o instituto arrecadou perto de 8,5 M de pontos de endereços e na Colômbia, 5,5 M de pontos. Negociações estão acontecendo em todos os países com boas perspectivas de liberação de pontos de endereços pelos Institutos de Estatistica de Colômbia, Peru e Argentina. Uma API de geocodifcação, desenvolvida pelo Instituto, foi lançada em um webinar em 22/12/21, a qual ilustra, pelo entusiasmo dos participantes, quanto estes dados livres vão ajudar os países a salvar vidas, economizar combustível e tempo.
</p>
</section>


<section id="sec3">
<h1>Balanço do adiantamento do projeto Primeira Infância</h1>

<p>
Filipe Rocha, que lidera este projeto, explicou que foi fechado um projeto de patrocínio da Fundação Bernard Van Leer da Holanda, voltado para o desenvolvimento de uma plataforma tecnológica de monitoramento das políticas da primeira infância que será disponibilizada aos municípios da Rede Urban 95 (24 municípios do Brasil), com os objetivos de desenvolver uma cultura de dados na gestão municipal e identificar crianças e gestantes em situação de risco para então contribuir com ações de proteção social e proteção à vida. O projeto com duração de 30 meses e iniciado em março de 2021 está atualmente em nove municípios de diferentes estados e é pautado na perspectiva municipal, baseada na prestação de serviços públicos à primeira infância. Os municípios interessados desenvolvem o projeto por meio de uma equipe intersetorial e encontram-se em diferentes etapas como levantamento inicial (tecnologia, dados e serviços), acesso à própria plataforma, acesso ao primeiro alerta de risco estabelecido e discussão sobre outros possíveis alertas.
</p>
</section>


<section id="sec4">
<h1>Confirmação dos membros da diretoria</h1>

<p>Os membros da diretoria foram confirmados em seus cargos. Thierry Alain Jean Como Primeiro Presidente e Filipe Rocha Silva como Segundo Presidente.</p>
</section>


<p>Nada mais havendo para ser tratado, foi encerrada a reunião desta assembleia geral, lavrando-se a presente ata, assinada pelo presidente desta assembleia e, também Primeiro Presidente Eleito, Thierry Alain Jean e, por último, pelo secretário que assistiu esta assembleia Filipe Rocha Silva.
</p>



<footer>
<p class="toRight"><span itemprop="locationCreated">São Paulo</span>, 
  <time datetime="2008-12-27" itemprop="dateCreated">27 de dezembro de 2021</time>
</p>

<table class="assign">
  <caption>ASSINAM ESTE DOCUMENTO</caption>
  <tbody>
  <tr><td colspan="2"></td></tr>
  <tr><td width="65%"><span class="aname">Thierry Alain Jean</span><br><small>(presidente da Assembleia e primeiro presidente do Instituto)</small></td>
      <td>CPF&nbsp;116.838.238-69</td>
  </tr>
 <tr><td colspan="2"></td></tr>
  <tr><td><span class="aname">Filipe Rocha Silva</span><br><small>(secretário da Assembleia e segundo presidente do Instituto)</small></td>
      <td>CPF&nbsp;365.610.158-27</td>
  </tr>
</tbody></table>


</footer>

</main><!-- /corpoPrincipal -->



<meta itemprop="license" content="https://creativecommons.org/publicdomain/zero/1.0/deed.pt_BR">
</article><!-- \AtaAG -->


</body></html>
```
