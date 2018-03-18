# 1.0 Busca Sequencial 

É a forma mais simples de se realizar uma busca, sendo aplicável à tabela como vetor ou lista encadeada. De maneira simplista, a dinâmica da busca consiste em passar de registro em registro em busca da chave solicitada, sendo esse o critério de parada. Um exemplo : 

`for (i=0; i<n; i++)`
`  if (A[i]==x)`
`    return(i); /*Encontrou registro*/`
`return(-1); /*Não encontrou registro*/`

![Busca Sequencial](https://sites.google.com/site/labworksharvin/_/rsrc/1373987242005/home/5-b/images%20%284%29.jpg)

É importante lembrar de evitar a explosão de índice do vetor.