# SPED-NFE
Biblioteca para geração e comunicação das NFe com as SEFAZ autorizadoras, e visa fornecer os meios para gerar, assinar e enviar os dados relativos ao projeto Sped NFe das SEFAZ.
## Atualizado

- NT 2020.006 Intermediarios
- NT 2020.007 Evento Ator Interessado na NFe - Transportador
- NT 2021_001 Evento de COMPROVANTE DE ENTREGA
- NT 2021.004 v1.20 Regras de Validação e Novos Campos (válido em produção a partir de 16/05/2022)

`NOTA: Estas NT afetam principalmente o uso do TXT para conversão em XML, mesmo que os campos ainda não sejam exigidos.`

### TODO: A conversão com o PADRÃO SEBRAE ainda está incompleta!!
## Estados atendidos
### NFe (modelo 55) TODOS
<h3 dir="auto"><a id="user-content-nfce-modelo-65-todos" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#nfce-modelo-65-todos"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3 dir="auto">NFCe (modelo 65) Todos</h3>
<h3 dir="auto"><a id="user-content-nfe-com-ecpf-emissor-pessoa-física" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#nfe-com-ecpf-emissor-pessoa-física"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3 dir="auto">NFe com eCPF (emissor pessoa física)</h3>
<blockquote>
<p dir="auto">Os estados de <strong>CE</strong>, <strong>PR</strong> e <strong>SP</strong> <strong>NÃO ACEITAM EMISSÃO com eCPF</strong></p>
</blockquote>
<blockquote>
<p dir="auto">AM e GO não foi possivel verificar por problemas na comunicação</p>
</blockquote>
<blockquote>
<p dir="auto">Todos os demais estados (aparentemente) já aceitam emissão por eCPF</p>
</blockquote>
<p dir="auto">Este pacote é aderente com os <a href="https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md">PSR-1</a>, <a href="https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md">PSR-2</a> e <a href="https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md">PSR-4</a>. Se você observar negligências de conformidade, por favor envie um patch via pull request.</p>
<p dir="auto">Não deixe de se cadastrar no <a href="http://groups.google.com/group/nfephp" rel="nofollow">grupo de discussão do NFePHP</a> para acompanhar o desenvolvimento e participar das discussões e tirar dúvidas!</p>
<h2 dir="auto"><a id="user-content-install" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#install"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Install</h2>
<p dir="auto"><strong>Este pacote está listado no <a href="https://packagist.org/" rel="nofollow">Packgist</a> foi desenvolvido para uso do <a href="https://getcomposer.org/" rel="nofollow">Composer</a>, portanto não será explicitada nenhuma alternativa de instalação.</strong></p>
<p dir="auto"><em>E deve ser instalado com:</em></p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>composer require nfephp-org/sped-nfe</pre></div>
<p dir="auto">Ou ainda alterando o composer.json do seu aplicativo inserindo:</p>
<div class="highlight highlight-source-json notranslate position-relative overflow-auto"><pre><span class="pl-ent">"require"</span>: {
    <span class="pl-ent">"nfephp-org/sped-nfe" </span>: <span class="pl-s"><span class="pl-pds">"</span>^5.0<span class="pl-pds">"</span></span>
}</pre></div>
<p dir="auto"><em>Para utilizar o pacote em desenvolvimento (branch master) deve ser instalado com:</em></p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>composer require nfephp-org/sped-nfe:dev-master</pre></div>
<p dir="auto"><em>Ou ainda alterando o composer.json do seu aplicativo inserindo:</em></p>
<div class="highlight highlight-source-json notranslate position-relative overflow-auto"><pre><span class="pl-ent">"require"</span>: {
    <span class="pl-ent">"nfephp-org/sped-nfe" </span>: <span class="pl-s"><span class="pl-pds">"</span>dev-master<span class="pl-pds">"</span></span>
}</pre></div>
<blockquote>
<p dir="auto">NOTA: Ao utilizar este pacote na versão em desenvolvimento
 não se esqueça de alterar o composer.json da sua aplicação para aceitar
 pacotes em desenvolvimento, alterando a propriedade "minimum-stability"
 de "stable" para "dev".</p>
<div class="highlight highlight-source-json notranslate position-relative overflow-auto"><pre><span class="pl-ent">"minimum-stability"</span>: <span class="pl-s"><span class="pl-pds">"</span>dev<span class="pl-pds">"</span></span></pre></div>
</blockquote>
<h2 dir="auto"><a id="user-content-requirements" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#requirements"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Requirements</h2>
<p dir="auto">Para que este pacote possa funcionar são necessários os seguintes requisitos do PHP e outros pacotes dos quais esse depende.</p>
<ul dir="auto">
<li>PHP 7.x (minimo PHP 7.4 veja sempre nos badges)</li>
<li>ext-curl</li>
<li>ext-dom</li>
<li>ext-json</li>
<li>ext-gd</li>
<li>ext-mbstring</li>
<li>ext-mcrypt</li>
<li>ext-openssl</li>
<li>ext-soap</li>
<li>ext-xml</li>
<li>ext-zip</li>
<li><a href="https://github.com/nfephp-org/sped-common">sped-common</a></li>
</ul>
<blockquote>
<p dir="auto">Para outras ações necessárias ao SPED, podem ser usados (opcionalmente) outros pacotes, como:</p>
</blockquote>
<blockquote>
<ul dir="auto">
<li><a href="https://github.com/nfephp-org/sped-da">sped-da</a> Geração dos documentos impressos (DANFE, DACTE, etc.)</li>
<li><a href="https://github.com/nfephp-org/sped-mail">sped-mail</a> Envio de email com as notas e outros documentos fiscais</li>
<li><a href="https://github.com/nfephp-org/sped-ibpt">sped-ibpt</a> Consulta dos impostos aproximados na venda a consumidor</li>
<li><a href="https://github.com/nfephp-org/sped-gnre">sped-gnre</a> Geração do GNRE</li>
<li><a href="https://github.com/nfephp-org/posprint">posprint</a> Impressão de documentos em impressoras térmicas POS</li>
</ul>
</blockquote>
<h2 dir="auto"><a id="user-content-como-eu-faço-uso-desta-api-no-meu-projeto" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#como-eu-faço-uso-desta-api-no-meu-projeto"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Como eu faço uso desta API no meu projeto?</h2>
<p dir="auto">Primeiro, esta API faz uso dos recursos mais atuais do PHP para classes e objetos, portanto abaixo vai um exemplo ERRADO de uso:</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>require 'sped-nfe/src/Make.php';

$nfe = new Make();
</code></pre></div>
<p dir="auto">Portanto, você deve primeiro entender que para usar esta 
API você precisará trabalhar com NAMESPACES pois esta API trabalha com 
NAMESPACES.</p>
<p dir="auto">Agora que você sabe que NAMESPACES é requerido, o uso correto para o exemplo acima seria:</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>// VENDOR_DIR = pasta vendor da sua instalação composer
require VENDOR_DIR . 'autoload.php';

use NFePHP\NFe\Make;

$nfe = new Make();
</code></pre></div>
<h2 dir="auto"><a id="user-content-donations" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#donations"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Donations</h2>
<p dir="auto"><strong>Estamos em busca de <em>doadores</em> e <em>patrocinadores</em>
 para ajudar a financiar parte do desenvolvimento deste pacote e de 
outros pacotes, aqueles que estiverem interessados por favor entrem em 
contato com o autor pelo email <a href="mailto:linux.rlm@gmail.com">linux.rlm@gmail.com</a></strong></p>
<p dir="auto">Este é um projeto totalmente <em>Open Source</em>, para 
usá-lo, copiá-lo ou modificá-lo você não paga absolutamente nada. Porém 
para continuarmos a mantê-lo de forma adequada é necessária alguma 
contribuição seja feita, seja auxiliando na codificação, na 
documentação, na realização de testes e identificação de falhas e BUGs.</p>
<p dir="auto">Mas também, caso você ache que qualquer informação obtida 
aqui, lhe foi útil e que isso vale algum dinheiro e está disposto a doar
 algo, sinta-se livre para enviar qualquer quantia, seja diretamente ao 
autor ou através do PayPal e do PagSeguro.</p>
<animated-image data-catalyst="">
      <span class="AnimatedImagePlayer" data-target="animated-image.player">
        <a data-target="animated-image.replacedLink" class="AnimatedImagePlayer-images" href="https://www.paypal.com/cgi-bin/webscr?cmd=_donations&amp;business=linux%2erlm%40gmail%2ecom&amp;lc=BR&amp;item_name=NFePHP%20OpenSource%20API&amp;item_number=nfephp&amp;currency_code=BRL&amp;bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHostedGuest" target="_blank">
          
        <span data-target="animated-image.imageContainer">
            <img data-target="animated-image.replacedImage" alt="Doar com Paypal" class="AnimatedImagePlayer-animatedImage" src="https://camo.githubusercontent.com/8f55a46c20795d9ef6b57bc69da9c89646335da4b71a49c7f7c5e058ad84e736/68747470733a2f2f7777772e70617970616c6f626a656374732e636f6d2f70745f42522f42522f692f62746e2f62746e5f646f6e61746543435f4c472e676966" style="display: block; opacity: 1;">
          </span></a>
        
        
      </span></animated-image>
<animated-image data-catalyst="">
      <span class="AnimatedImagePlayer" data-target="animated-image.player">
        <a data-target="animated-image.replacedLink" class="AnimatedImagePlayer-images" href="https://pag.ae/bkXPq4" target="_blank">
          
        <span data-target="animated-image.imageContainer">
            <img data-target="animated-image.replacedImage" alt="Doar PagSeguro" class="AnimatedImagePlayer-animatedImage" src="https://camo.githubusercontent.com/136dae6602e4db75908f7de8895c4bd9cbfd4c42afe0cc125031458d9193ecc1/68747470733a2f2f7374632e70616773656775726f2e756f6c2e636f6d2e62722f7075626c69632f696d672f626f746f65732f646f61636f65732f3132307835332d646f61722e676966" style="display: block; opacity: 1;">
          </span></a>
        
        
      </span></animated-image>
<h2 dir="auto"><a id="user-content-acknowledgments" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#acknowledgments"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Acknowledgments</h2>
<ul dir="auto">
<li>A todos os colegas que colaboram de alguma forma com o desenvolvimento contínuo desta API.</li>
</ul>


  | A JetBrains pelo fornecimento de uma licença do PHPStorm um dos melhores IDE para desenvolvimento em PHP.
-- | --



<h2 dir="auto"><a id="user-content-documentation" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#documentation"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Documentation</h2>
<p dir="auto">O processo de documentação ainda está no inicio, mas já existem alguns documentos úteis.</p>
<p dir="auto"><a href="https://github.com/nfephp-org/sped-nfe/blob/master/docs/Funcionalidades.md">Documentação</a></p>
<h2 dir="auto"><a id="user-content-contributing" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#contributing"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Contributing</h2>
<p dir="auto">Para contribuir com correções de BUGS, melhoria no código,
 documentação, elaboração de testes ou qualquer outro auxílio técnico e 
de programação por favor observe o <a href="https://github.com/nfephp-org/sped-nfe/blob/master/CONTRIBUTING.md">CONTRIBUTING</a> e o  <a href="https://github.com/nfephp-org/sped-nfe/blob/master/CONDUCT.md">Código de Conduta</a> para maiores detalhes.</p>
<h2 dir="auto"><a id="user-content-change-log" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#change-log"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Change log</h2>
<p dir="auto">Acompanhe o <a href="https://github.com/nfephp-org/sped-nfe/blob/master/CHANGELOG.md">CHANGELOG</a> para maiores informações sobre as alterações recentes.</p>
<h2 dir="auto"><a id="user-content-testing" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#testing"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Testing</h2>
<p dir="auto">Todos os testes são desenvolvidos para operar com o PHPUNIT</p>
<h2 dir="auto"><a id="user-content-security" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#security"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Security</h2>
<p dir="auto">Caso você encontre algum problema relativo a segurança, 
por favor envie um email diretamente aos mantenedores do pacote ao invés
 de abrir um ISSUE.</p>
<h2 dir="auto"><a id="user-content-credits" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#credits"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">Credits</h2>
<p dir="auto">Roberto L. Machado (owner and developer)</p>
<h2 dir="auto"><a id="user-content-license" class="anchor" aria-hidden="true" href="https://github.com/nfephp-org/sped-nfe#license"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2 dir="auto">License</h2>
<p dir="auto">Este pacote está diponibilizado sob LGPLv3 ou MIT License (MIT). Leia  <a href="https://github.com/nfephp-org/sped-nfe/blob/master/LICENSE.md">Arquivo de Licença</a> para maiores informações.</p>SPED-NFE

Biblioteca para geração e comunicação das NFe com as SEFAZ autorizadoras, e visa fornecer os meios para gerar, assinar e enviar os dados relativos ao projeto Sped NFe das SEFAZ.
Atualizado

    NT 2020.006 Intermediarios
    NT 2020.007 Evento Ator Interessado na NFe - Transportador
    NT 2021_001 Evento de COMPROVANTE DE ENTREGA
    NT 2021.004 v1.20 Regras de Validação e Novos Campos (válido em produção a partir de 16/05/2022)

    NOTA: Estas NT afetam principalmente o uso do TXT para conversão em XML, mesmo que os campos ainda não sejam exigidos.

TODO: A conversão com o PADRÃO SEBRAE ainda está incompleta!!

Utilize o chat do Gitter para iniciar discussões específicas sobre o desenvolvimento deste pacote.

PHP Supported Version Actions Chat

Latest Stable Version Latest Version on Packagist License Total Downloads

Issues Forks Stars
Estados atendidos
NFe (modelo 55) TODOS
NFCe (modelo 65) Todos
NFe com eCPF (emissor pessoa física)

    Os estados de CE, PR e SP NÃO ACEITAM EMISSÃO com eCPF

    AM e GO não foi possivel verificar por problemas na comunicação

    Todos os demais estados (aparentemente) já aceitam emissão por eCPF

Este pacote é aderente com os [PSR-1](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md), [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) e [PSR-4](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md). Se você observar negligências de conformidade, por favor envie um patch via pull request.

Não deixe de se cadastrar no [grupo de discussão do NFePHP](http://groups.google.com/group/nfephp) para acompanhar o desenvolvimento e participar das discussões e tirar dúvidas!
Install

Este pacote está listado no [Packgist](https://packagist.org/) foi desenvolvido para uso do [Composer](https://getcomposer.org/), portanto não será explicitada nenhuma alternativa de instalação.

E deve ser instalado com:

composer require nfephp-org/sped-nfe

Ou ainda alterando o composer.json do seu aplicativo inserindo:

"require": {
    "nfephp-org/sped-nfe" : "^5.0"
}

Para utilizar o pacote em desenvolvimento (branch master) deve ser instalado com:

composer require nfephp-org/sped-nfe:dev-master

Ou ainda alterando o composer.json do seu aplicativo inserindo:

"require": {
    "nfephp-org/sped-nfe" : "dev-master"
}

    NOTA: Ao utilizar este pacote na versão em desenvolvimento não se esqueça de alterar o composer.json da sua aplicação para aceitar pacotes em desenvolvimento, alterando a propriedade "minimum-stability" de "stable" para "dev".

    "minimum-stability": "dev"

Requirements

Para que este pacote possa funcionar são necessários os seguintes requisitos do PHP e outros pacotes dos quais esse depende.

    PHP 7.x (minimo PHP 7.4 veja sempre nos badges)
    ext-curl
    ext-dom
    ext-json
    ext-gd
    ext-mbstring
    ext-mcrypt
    ext-openssl
    ext-soap
    ext-xml
    ext-zip
    [sped-common](https://github.com/nfephp-org/sped-common)

    Para outras ações necessárias ao SPED, podem ser usados (opcionalmente) outros pacotes, como:

        [sped-da](https://github.com/nfephp-org/sped-da) Geração dos documentos impressos (DANFE, DACTE, etc.)
        [sped-mail](https://github.com/nfephp-org/sped-mail) Envio de email com as notas e outros documentos fiscais
        [sped-ibpt](https://github.com/nfephp-org/sped-ibpt) Consulta dos impostos aproximados na venda a consumidor
        [sped-gnre](https://github.com/nfephp-org/sped-gnre) Geração do GNRE
        [posprint](https://github.com/nfephp-org/posprint) Impressão de documentos em impressoras térmicas POS

Como eu faço uso desta API no meu projeto?

Primeiro, esta API faz uso dos recursos mais atuais do PHP para classes e objetos, portanto abaixo vai um exemplo ERRADO de uso:

require 'sped-nfe/src/Make.php';

$nfe = new Make();

Portanto, você deve primeiro entender que para usar esta API você precisará trabalhar com NAMESPACES pois esta API trabalha com NAMESPACES.

Agora que você sabe que NAMESPACES é requerido, o uso correto para o exemplo acima seria:

// VENDOR_DIR = pasta vendor da sua instalação composer
require VENDOR_DIR . 'autoload.php';

use NFePHP\NFe\Make;

$nfe = new Make();

Donations

Estamos em busca de doadores e patrocinadores para ajudar a financiar parte do desenvolvimento deste pacote e de outros pacotes, aqueles que estiverem interessados por favor entrem em contato com o autor pelo email [linux.rlm@gmail.com](mailto:linux.rlm@gmail.com)

Este é um projeto totalmente Open Source, para usá-lo, copiá-lo ou modificá-lo você não paga absolutamente nada. Porém para continuarmos a mantê-lo de forma adequada é necessária alguma contribuição seja feita, seja auxiliando na codificação, na documentação, na realização de testes e identificação de falhas e BUGs.

Mas também, caso você ache que qualquer informação obtida aqui, lhe foi útil e que isso vale algum dinheiro e está disposto a doar algo, sinta-se livre para enviar qualquer quantia, seja diretamente ao autor ou através do PayPal e do PagSeguro.
Doar com Paypal
Doar PagSeguro
Acknowledgments

    A todos os colegas que colaboram de alguma forma com o desenvolvimento contínuo desta API.

JetBrains 	A JetBrains pelo fornecimento de uma licença do PHPStorm um dos melhores IDE para desenvolvimento em PHP.
Documentation

O processo de documentação ainda está no inicio, mas já existem alguns documentos úteis.

[Documentação](https://github.com/nfephp-org/sped-nfe/blob/master/docs/Funcionalidades.md)
Contributing

Para contribuir com correções de BUGS, melhoria no código, documentação, elaboração de testes ou qualquer outro auxílio técnico e de programação por favor observe o [CONTRIBUTING](https://github.com/nfephp-org/sped-nfe/blob/master/CONTRIBUTING.md) e o [Código de Conduta](https://github.com/nfephp-org/sped-nfe/blob/master/CONDUCT.md) para maiores detalhes.
Change log

Acompanhe o [CHANGELOG](https://github.com/nfephp-org/sped-nfe/blob/master/CHANGELOG.md) para maiores informações sobre as alterações recentes.
Testing

Todos os testes são desenvolvidos para operar com o PHPUNIT
Security

Caso você encontre algum problema relativo a segurança, por favor envie um email diretamente aos mantenedores do pacote ao invés de abrir um ISSUE.
Credits

Roberto L. Machado (owner and developer)
License

Este pacote está diponibilizado sob LGPLv3 ou MIT License (MIT). Leia [Arquivo de Licença](https://github.com/nfephp-org/sped-nfe/blob/master/LICENSE.md) para maiores informações.
