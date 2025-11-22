# PHPAGI – Versão Atualizada e Compatível com PHP 8

Este repositório contém uma versão atualizada do PHPAGI, originalmente disponibilizado no SourceForge e atualmente espelhado no GitHub em:

## 📌 Projeto oficial:
https://github.com/welltime/phpagi

Com o passar dos anos, o código original deixou de receber atualizações e tornou-se incompatível com versões modernas do PHP, especialmente o PHP 8+, que possui regras mais rígidas de tipagem, construtores e tratamento de variáveis.

Este repositório foi criado para disponibilizar uma versão revisada, corrigida e funcional do PHPAGI para quem ainda utiliza AGI Scripts com Asterisk e precisa de compatibilidade com ambientes modernos.




## 🚀 O que foi feito nesta versão

Foram aplicadas diversas melhorias para garantir funcionamento estável no PHP 8:

### ✔️ Ajustes de compatibilidade com PHP 8

Remoção de referências inválidas.

Correções de parâmetros passando por referência quando não permitido.

Ajuste em funções depreciadas.





## 📦 Instalação

Basta clonar este repositório no local onde você armazena seus scripts AGI no Asterisk:
```
cd /var/lib/asterisk/agi-bin
```

```
git clone https://github.com/giannicodemus/phpagi-php8.git
```


Ou apenas baixar o arquivo desejado diretamente.



## 🧪 Uso Básico

Exemplo simples de uso em um script AGI:
```
#!/usr/bin/php
<?php

include_once "phpagi/phpagi.php";

$agi = new AGI();

$agi->answer();
$agi->exec("NoOp","Teste");
$agi->exec("Playback", "tt-monkeys");
```


Dê permissão de execução ao arquivo:
```
chmod +x seu_script.php
```

E referencie no dialplan:

exten => 100,1,AGI(seu_script.php)


## 📚 Documentação Oficial

Embora esta versão seja corrigida e atualizada, toda a documentação original permanece válida e pode ser consultada em:

🔗 Repositório oficial atualizado:
https://github.com/welltime/phpagi



## 📄 Documentação original:
Incluída dentro do próprio projeto oficial.



## 🎯 Objetivo do Projeto

Este repositório existe para:

Manter o legado do PHPAGI vivo.

Permitir que quem ainda utiliza Asterisk + PHP continue usando AGI sem dor de cabeça.

Oferecer uma versão moderna e funcional, pronta para produção.

Se você utiliza Asterisk, AGI e PHP 8, este material foi feito para você.




## 🙌 Agradecimento Final

Espero ter ajudado!

Se este repositório te ajudou, eu te convido a conhecer a Escola do VoIP e a mim, Gian Nicodemus:

🌐 https://www.escoladovoip.com.br

📸 https://www.instagram.com/escoladovoip/

👤 https://instagram.com/gian.nicodemus

▶️ https://www.youtube.com/c/GianNicodemus

🏢 https://evence.com.br/

💼 https://evencetecnologia.com.br/

Muito obrigado!
