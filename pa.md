# **PA: Product and Presentation**

For Minecraft players seeking to better manage their multiplayer worlds, MineMax is a platform that offers a project management platform catered to the Minecraft community. With the ability to manage their world's activities on multiple scales, be it a measly task or the project it belongs to, players can build healthier and more organized playing spaces for everyone.


## **A9: Product**

MineMax is a project management website with a Minecraft theme, aiming to ease the management of worlds and all the projects that happen inside.


### **1. Installation**

[Link to the release with the final version of the source code in the group's Git repository](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/tags/PA).

Full Docker command to start the image available at the group's GitLab Container Registry using the production database:

```
docker run -it -p 8000:80 --name=lbaw2314 -e DB_DATABASE="lbaw2314" -e DB_SCHEMA="lbaw2314" -e DB_USERNAME="lbaw2314" -e DB_PASSWORD="xWIZKegX" git.fe.up.pt:5050/lbaw/lbaw2324/lbaw2314
```



### **2. Usage**

URL to the product: [http://lbaw2314.lbaw.fe.up.pt](http://lbawYYgg.lbaw.fe.up.pt)


### **2.1. Administration Credentials**

Administration URL: [http://lbaw2314.lbaw.fe.up.pt](http://lbawYYgg.lbaw.fe.up.pt) (when logged in as admin)


<table>
  <tr>
   <td><strong>Username</strong>
   </td>
   <td><strong>Password</strong>
   </td>
  </tr>
  <tr>
   <td>MineMaxAdmin
   </td>
   <td>admin
   </td>
  </tr>
</table>



### **2.2. User Credentials**


<table>
  <tr>
   <td><strong>Username</strong>
   </td>
   <td><strong>Password</strong>
   </td>
  </tr>
  <tr>
   <td>mcfan_2004
   </td>
   <td>password
   </td>
  </tr>
  <tr>
   <td>up202100000
   </td>
   <td>password
   </td>
  </tr>
  <tr>
   <td>john_doe
   </td>
   <td>password
   </td>
  </tr>
</table>



### **2.3 MailTrap Credentials**


<table>
  <tr>
   <td><strong>Username</strong>
   </td>
   <td><strong>Password</strong>
   </td>
  </tr>
  <tr>
   <td>664961423fuhaochang@gmail.com
   </td>
   <td>lbaw2324
   </td>
  </tr>
</table>



### **3. Application Help**

In order to aid our users navigate through our application, help-related features were integrated alongside the core functionalities. These features manifest as alert messages, action feedback, error feedback messages, the Main Features page, the FAQs page, the About page and the Contact Us page. The pages mentioned can be accessed through the bottom navigation bar, or through their URL paths - /main-features, /faq, /about and /contacts.

Alert Messages:
On dangerous actions, such as any deletion or removal, as well as increasing or decreasing members permissions/access, we’ve added a pop up to confirm the users’ intention, and notify of the action’s success.

![image1](uploads/743ada387d44eae961708b090fb16a48/Screenshot__70_.png)

![image2](uploads/16689e525af081a3412760c652a9d233/Screenshot__71_.png)

Action feedback:

When an action is completed successfully, the user is notified through a message at the top of the screen.

![image3](uploads/985aa222f25abab01e6d1673f2047ffa/Screenshot__72_.png)


Error Feedback:

In case a user makes an error when trying to perform an action, for example, adding a member to a project, not only are they informed their request is invalid, but some feedback is given, pointing to a possible mistake, when appropriate.

![image3](uploads/3f15955c633b95f51ea957cb203100ba/Screenshot_2023-12-21_210158.png)

![image4](uploads/a33ffcd8cd059c9083205b51f9cc5cf6/Screenshot_2023-12-21_210111.png)


Main Features page:

The main features page highlights the site's main features categorized by topics, aiming to inform users about its functionalities.

FAQs page:

In this page, editable by the administrators of the website, users can read common questions, and respective answers, that might help them figure out their own doubts.

About page:

This page provides a better understanding of the project's concept and its mission. It aims to help users grasp the essence and purpose of the project.

Contact Us page:

This page discloses the team's contact information, helping establish a connection between users and the developers.


### **4. Input Validation**

In the client, most validation is done through specifying types in the inputs (such as type=”date”). Below we can see an example of trying to type text in a number field.

![image5](uploads/8936b1c3349b1636ca7a54e4384f14a3/image5.png)

In the server, validation is done with custom Laravel Request classes and their myriad of validation rules. Below we can see what happens if we try to pick a deadline in the past.

![image6](uploads/16b17599da4321b1f1b5812e06b43937/image8.png)

We also considered input sanitization in terms of html tags and script tags so scripting through input fields isn’t available.
Example of one would be tag creation where the html tags are stripped using strip_tags():

![image7](uploads/4447521f593bd9d21049183d48413f2f/image1.png)



### **5. Check Accessibility and Usability**


#### Acessibilidade (17/18)

[Checklist PDF](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/blob/8c36eb4ccac2252167859b479d3a12efc9b61e2a/docs/Checklist%20de%20Acessibilidade.pdf)


##### Elementos Não Textuais


- [x] **Todas as imagens têm um texto alternativo (alt)**

Todas as imagens devem ter o atributo "alt". O texto alternativo deve ser usado sempre que a imagem transmite algo relevante para o conteúdo. O texto deve ser breve e percetível. Nas imagens que não adicionam informação relevante (ex: imagem de uma bola de futebol num artigo sobre futebol), o atributo "alt" tem de existir na mesma, mas neste caso deve estar vazio, ex: alt="".

- [x] **Os itens não textuais têm uma versão alternativa em texto**

Todas as imagens, ilustrações, ou outros elementos não textuais devem ter uma forma de poderem ser lidos. Isto pode ser feito através do atributo "alt" nas imagens, mas também através de outras técnicas que permitam sempre mostrar uma versão alternativa do mesmo conteúdo.

	
- [x] **Não são usadas imagens que contêm blocos de texto**

Nunca devem ser usadas imagens para mostrar blocos de texto. Todos os blocos de texto devem estar no formato texto e nunca dentro de uma imagem. Isto não só aumenta em várias vezes o peso da página, como torna esse conteúdo invisível para quem precisa de usar tecnologias assistivas.


##### Formulários


- [x] **Todos os campos dos formulários têm uma &lt;label> associada**

Todos os campos de preenchimento (input, select, textarea, etc) têm de ter uma label associada. As labels permitem que o título do campo seja clicável, aumentando a zona clicável nas checkboxes e radio-buttons e facilitando a leitura do formulário por tecnologias assistivas (ex: screen-reader) Para associar uma label a um campo, basta corresponder o atributo "for" da label com o "id" do input, ex: &lt;label for="nome">Nome: &lt;/label>&lt;input id="nome" type="text" /> ou &lt;label>Nome: &lt;input id="nome" type="text" />&lt;/label>

- [x] **São usados &lt;fieldset> e &lt;legend> para agrupar os vários campos nos formulários**

Devem ser usados fieldsets para criar grupos de campos e organizar melhor os formulários. Cada grupo pode (e deve) ter um título, através da tag &lt;legend>.

- [x] **O envio dos formulários é feito via input/button e não através de links e JavaScript**

Todos os formulários devem funcionar nativamente, ou seja, através do botão de submit. Os formulários nunca podem depender exclusivamente de JavaScript para funcionar.

- [x] **Os erros nos formulários são indicados em texto e junto do campo que contém o erro**

As mensagens de erro devem estar indicadas junto aos campos que contêm o erro e não apenas no topo ou no final do formulário. Isto permite contextualizar melhor os erros e ajuda a perceber onde é que os utilizadores têm de os corrigir.


##### Uso da cor e elementos que piscam

- [x] **Não é usada apenas a cor para transmitir informação**

Nunca se deve usar apenas a cor para transmitir alguma informação. Juntamente com a cor, devem ser usados outros elementos que possam transmitir a informação pretendida, por exemplo, nas mensagens de erro, não usar apenas o vermelho. A cor deve ser acompanhada de um ícone ou outro elemento que permita reconhecer que tipo de mensagem é.

- [x] **Não há elementos que piscam ou mudam de cores repetidamente**

Não usar elementos que façam a página piscar ou mudar de cor em frequências superiores a 2Hz e inferiores a 55Hz (1Hz = 1 rotação/oscilação/imagem por segundo) Cinco por cento dos epilépticos são fotossensíveis e podem ter ataques causados por determinadas frequências de elementos a piscar.

- [x] **São fornecidos atalhos para saltar links repetitivos**

No topo das páginas deve haver um link (que pode estar escondido) que permita saltar diretamente para os conteúdos, de modo a que os utilizadores que precisem de tecnologia assistiva (ex: screen readers) não tenham que navegar por todos os links dos menus até chegarem finalmente ao conteúdo, em todas as páginas.

- [x] **O &lt;title> das páginas é claro, direto e percetível e está intimamente relacionado com o conteúdo da mesma**

Os títulos são usados pelos motores de busca para identificar as páginas. Se houver mais do que uma página com o mesmo título as mesmas não podem ser diferenciadas uma da outra pelos utilizadores ou pela funcionalidade de Favoritos do browser. Se o utilizador adicionar uma página aos favoritos, ele não deve ter que adicionar ou alterar o título da página manualmente. Para evitar confusões, o título da página deve ser semelhante ao título dos conteúdos existentes na página.


- [x] **O site é navegável usando apenas o teclado**

A navegação com o teclado é um ponto bastante importante na acessibilidade de um website. Desta forma, não deve ser removido o outline dos links no efeito :hover. Adicionalmente, deve-se duplicar todos os efeitos do :hover também para o :focus.


##### Semântica e Legibilidade 


- [x] **O conteúdo está estruturado de forma semântica**

O uso de cabeçalhos (&lt;h1>, &lt;h2>, &lt;h3>, ...), parágrafos (&lt;p>) e listas (&lt;ul>, &lt;ol>) serve para estruturar os conteúdos na página de forma semântica e dão significado ao texto. Permite criar um nível hierárquico entre os conteúdos e que faz sentido quando lido sem estilos (CSS). A forma como os conteúdos são apresentados deve seguir uma hierarquia direta desde o item mais importante até ao item menos importante. Não podem ser saltados níveis hierárquicos.

- [x] **O idioma da página está indicado no HTML**

Os screen-readers necessitam de saber em que linguagem está escrita a página para adaptarem a forma como vão ler os conteúdos. Por exemplo, se a página estiver em português e não for definido o idioma no HTML, o screen-reader vai usar um leitor inglês para ler texto em português, tornando-o imperceptível. Isto é tão simples como adicionar o atributo lang="pt-PT" à tag &lt;html>

- [x] **As tabelas têm headings &lt;th> definidos**

Devem ser usados cabeçalhos de linha ou de coluna para identificar claramente os conteúdos de uma tabela. Ao usar estes cabeçalhos torna-se mais fácil perceber quais são os títulos das linhas ou colunas e ajuda a perceber melhor a informação. Para os utilizadores com screen-readers, estes cabeçalhos ajudam a adequar a forma como o texto irá ser lido (ex: título » dados) em vez de ler a tabela indiscriminadamente de esquerda para a direita ou de cima para baixo.

- [x] **O site funciona com as imagens desativadas**

Ao desativar as imagens no browser, o site deve poder continuar a ser navegável e lido sem problemas.

- [ ] **O site é legível e navegável com o CSS desativado**

Ao desativar o CSS, devemos poder continuar a navegar e a ler os conteúdos do site sem problemas

- [x] **O site é legível aumentando o texto 2 vezes**

Ao aumentar o texto em pelo menos 2x o site não deverá partir (os textos devem continuar a ser legíveis, e os menus navegáveis).


#### Usabilidade (26/28)

[Checklist PDF](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/blob/4d92007fecc29ca2d689a1d22ceeaa4e696c0808/docs/Checklist%20de%20Usabilidade.pdf)


##### Navegação e Feedback

- [x] **É sempre fornecido feedback sobre as ações do utilizador**

O utilizador deve receber sempre feedback imediato sobre as suas ações, de modo a saber que o sistema recebeu o seu comando e o está a processar. Este feedback pode ser fornecido de várias formas: quando o utilizador passa sobre um link (a:hover); quando o utilizador clica num link (a:active); quando o utilizador navega com o teclado (a:focus); quando o utilizador está a preencher campos de formulários (input[type=text]:focus, textarea:focus); quando o utilizador clica num link que abre na mesma página (#id:target); e/ou quando a ação desencadeada pelo utilizador demora a ser processada (barra de progresso, ícone de "loading" ou outra informação que dê a sensação de que a ação está a decorrer e que o utilizador deve esperar pela sua finalização).


- [x] **É fornecido feedback sobre a localização do utilizador**

Devemos informar sempre a localização do utilizador, preferencialmente através de um feedback visual claro no menu, indicando a secção em que o utilizador se encontra. Esta informação pode ainda ser complementada com navegação do tipo "breadcrumb" no caso de haver mais de 2 níveis hierárquicos de navegação.

- [x] **Os títulos dos links e menus são claros e perceptíveis**

Os textos nos menus devem ser claramente perceptíveis de forma a que o utilizador consiga perceber à partida quais os conteúdos que irá ver se clicar num determinado link. Sempre que possível deve ser evitado o uso de abreviaturas nos menus principais.

- [x] **Os itens clicáveis têm aspeto clicável e diferente do resto do conteúdo**

Os itens clicáveis devem ser claramente distinguíveis dos restantes itens. Os links no meio do texto devem ser imediatamente identificáveis como tal e não se devem confundir com o resto do texto. Uma vez definido o aspeto dos links, esse aspeto deve ser mantido idêntico em todas as restantes páginas do site.

- [x] **Os itens não clicáveis não se parecem com links ou botões**

Deve ser evitado o uso de textos sublinhados quando os mesmos não contêm links. Adicionalmente, no meio do texto, não devem ser usadas cores diferentes em palavras, frases ou parágrafos. Deve ser mantida uma consistência em que o texto mantém sempre a mesma cor ao longo de todas as páginas, pois o uso de texto numa cor diferente pode ser também associado à existência de um link para outra página. Mais grave ainda é usar a mesma cor escolhida para os links em texto que não é link (no caso de não se usar links sublinhados convém identificá-los com uma cor/aspeto diferente do resto do texto).

- [x] **O texto dos links faz sentido quando lido fora do contexto**

Os utilizadores devem poder olhar para os links e automaticamente perceber algo sobre o seu destino mesmo antes de clicarem. O uso de termos como "clique aqui" pode ser bastante contraprodutivo e quando lido fora do contexto não proporciona informação adicional.

- [x] **Não há links quebrados**

Os links devem ser testados de modo a que não haja links quebrados (para páginas inexistentes, ou para páginas incorretas)

- [x] **Existe padding suficiente nos links de paginação**

Nos links de paginação, deve ser criado um espaçamento extra (padding) à volta de cada link. Isto facilita a navegação uma vez que os links colocados apenas num caráter se tornam demasiado estreitos e difíceis de clicar. Ao criar este espaçamento extra aumenta-se a área clicável nos links e ao mesmo tempo dá-se um melhor feedback visual ao utilizador.

- [x] **As páginas são consistentes ao longo de todo o website**

A informação importante e os itens clicáveis (blocos de navegação principais e secundários) devem ser colocados sempre nos mesmos locais ao longo de todo o website.

- [ ] **Existe uma folha de estilos específica para impressão**

O site deve estar preparado para que os conteúdos possam ser lidos online ou em papel. Segundo alguns estudos, a razão pela qual os utilizadores optam por imprimir um artigo ou ler online é o tamanho do mesmo. Quanto maior for o tamanho do artigo, maior é a probabilidade dos utilizadores optarem por imprimi-lo em vez de o ler online. Assim, deve ser sempre fornecida a opção de imprimir os conteúdos de uma página web. Essa opção deve ser efectuada através de uma folha de estilos (CSS) específica para impressão e não através de um link que abre o mesmo artigo numa versão diferente (otimizada para impressão).

- [x] **Não são definidas alturas fixas para os elementos**

É importante que o aspeto gráfico não limite os conteúdos e que cresça consoante o aumento dos mesmos ou o aumento do tamanho do texto. Assim, os elementos gráficos não devem ter alturas fixas, pois os conteúdos que lá irão ser colocados dentro podem crescer mais do que a altura definida à partida, quebrando assim o layout.

- [x] **Os ícones usados são consistentes com as ações que executam**

Os ícones devem representar sempre as mesmas ações e não devem ser reaproveitados para outras ações diferentes ao longo do website.

- [x] **Não são usadas imagens decorativas no meio do HTML**

Deve ser evitado o uso de imagens decorativas no meio do HTML (ex: cantos arredondados, imagens de espaçamento, etc). Todos os elementos relacionados com a apresentação/decoração devem ser incluídos via CSS. Por outro lado, as imagens que transmitem informação importante ou que fazem parte do conteúdo devem ser incluídas diretamente na página através da tag IMG e não como imagem de fundo de uma DIV.


##### Legibilidade

- [x] **O espaçamento entre linhas foi aumentado para melhorar a legibilidade**

Deve ser mantido um espaçamento entre linhas mínimo de 1.4 pontos nos blocos de texto dos conteúdos (textos e artigos). Um maior espaçamento entre linhas ajuda a facilitar a leitura do texto e a reduzir a sensação de cansaço dos olhos após a leitura de textos compridos no ecrã. Este espaçamento pode ser facilmente adicionado através de uma linha de CSS: line-height:1.4;

- [x] **A informação crítica (que requer a atenção do utilizador) tem destaque suficiente na página**

A informação crítica pode ser de vários tipos, mas normalmente está relacionada com informação sobre conteúdos alterados na página ou validação de dados introduzidos pelo utilizador em formulários. Podem ser avisos, informações, ou erros. Não se deve abusar do efeito de highlight uma vez que ele é mais eficiente quando usado poucas vezes na página. Num site em que constantemente o utilizador é confrontado com texto highlight perde-se facilmente o efeito de chamar a atenção do utilizador.

- [x] **Só são usados blocos de texto a bold para destacar informação relevante na página**

Deve ser evitado o uso excessivo de texto a bold. O texto a bold deve ser usado apenas para dar destaque a determinadas palavras ou frases. O uso excessivo faz com que o ênfase que queremos dar aos elementos que destacamos perca o seu efeito. Se tudo está destacado, nada sobressai.

- [x] **Existe um contraste suficiente entre a cor dos textos e a cor de fundo**

A cor usada nos textos deve fazer um contraste suficiente com a cor de fundo para garantir uma boa legibilidade. Um mau contraste entre as duas cores pode tornar os textos ilegíveis para uma boa fatia da população, mesmo para pessoas com visão “normal”.


##### Formulários e Mensagens

- [x] **Os itens de preenchimento obrigatório são distinguíveis dos restantes**

Os utilizadores devem conseguir distinguir claramente os campos em que o preenchimento é obrigatório dos restantes campos. Hoje em dia, a maior parte dos websites usa um asterisco à frente do nome do campo para os identificar como obrigatórios; outros websites usam a palavra "obrigatório" em vez do asterisco. Ambas as soluções são válidas, mas o uso de um asterisco obriga a ter uma legenda no topo do formulário para indicar que os campos marcados com * são de preenchimento obrigatório.

- [x] **As mensagens de erro estão junto dos elementos que contêm o erro**

As mensagens de erro devem estar indicadas junto aos campos que contêm o erro e não apenas no topo ou no final do formulário. Isto permite contextualizar melhor os erros e ajuda a perceber onde é que os utilizadores têm de os corrigir.

- [x] **As ações principais são claramente distinguíveis das ações secundárias nos formulários**

Tem de haver uma diferenciação visual entre as ações principais e as ações secundárias de modo a evitar potenciais erros por parte do utilizador. Esta diferenciação também ajuda a perceber claramente qual a ação que confirma e qual a ação que cancela o formulário.

- [x] **Os formulários estão a funcionar e enviam para os recipientes corretos**

Os formulários devem ser todos testados e as contas de receção dos dados devem ser verificadas para confirmar que os dados foram recebidos com sucesso.

- [x] **A pesquisa está a funcionar e as mensagens de erro são adequadas**

O formulário de pesquisa deve devolver resultados para as pesquisas efetuadas e quando não há resultados deve ser mostrada uma mensagem a indicar que a pesquisa não devolveu resultados.


##### Ajuda

- [x] **Existe ajuda contextual nas interações mais complexas**

Uma vez que a maior parte das pessoas não costuma ler as intruções/ajuda antes de começar a usar um sistema, a forma mais útil de ajudar os utilizadores a navegar e a ultrapassar situações que podem ser mais complicadas é fornecer ajuda contextual, na altura certa e no local certo, onde sabemos que os utilizadores vão necessitar dela.

- [x] **As mensagens de erro ajudam a resolver o problema**

As mensagens de erro devem ser claras e devem ajudar o utilizador a corrigir o erro. Uma mensagem do tipo: "Ocorreu um erro ao preencher o formulário" não ajuda em nada a saber a razão pela qual ocorreu o erro nem como o corrigir.


##### Redes Sociais

- [x] **Foram adicionadas as tags "Open Graph"**

Devem ser adicionadas as tags Open Graph no início de todas as páginas de conteúdo que permitem indicar uma série de parâmetros sobre o conteúdo da página e que serão usados nas partilhas nas redes sociais.


##### Responsive

- [x] **O site foi testado em dispositivos de vários tamanhos**

Quando se desenvolverem websites responsive, os mesmos devem ser testados em vários dispositivos com ecrãs de tamanhos diferentes para confirmar que os layouts são corretamente aplicados.


##### Performance

- [x] **Todos os ficheiros estáticos foram minificados e comprimidos**

Todos os ficheiros estáticos (ex: CSS, JS e HTML) devem ser minificados e comprimidos. Isto permite poupar bastantes KB sempre que as páginas são carregadas.

- [x] **Os conteúdos foram otimizados para mobile**

É importante garantir que os conteúdos que um website responsive carrega estão otimizados para serem consumidos nestas circunstâncias. Isto inclui servir imagens mais leves, substituir elementos Flash (caso existam) por equivalentes em HTML5 (ex: players de vídeo) e reduzir os elementos decorativos ao menor número de itens e ficheiros possível.


### **6. HTML & CSS Validation**

HTML Validation:

* [World Page](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/blob/main/docs/HTML%20Validation%20-%20World%20Page.pdf?ref_type=heads)
* [Search Page](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/blob/main/docs/HTML%20Validation%20-%20Main%20Search.pdf?ref_type=heads)
* [Manage Members (Admin) Page](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/blob/main/docs/HTML%20Validation%20-%20Admin%20Manage%20Member%20Page.pdf?ref_type=heads)

There are two kinds of errors present. One is due to how Laravel formats the CSRF token field, the other is due to accessibility. If we keep those attributes on the &lt;label>, the HTML validator says it's an error, but if we remove it, the browser says it's a lack of accessibility.

[CSS Validation](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/blob/main/docs/CSS%20Validation.pdf?ref_type=heads):

Errors - each of the 60 errors found by the validator are Parse Errors, due to components in the css file defined without value, e.g. “  --tw-backdrop-blur:  ;”. Since this file is generated with the help of Tailwind, these errors are not under our control.

Warnings - again, the components warned about are generated by Tailwind and not used by us.


### **7. Revisions to the Project**

Multiple changes were made to the database’s schema during this phase, some due to Laravel requirements, others due to us needing more tables and/or columns to store everything that we wanted to.


<table>
  <tr>
   <td><strong>Database table</strong>
   </td>
   <td><strong>Changes</strong>
   </td>
  </tr>
  <tr>
   <td>users
   </td>
   <td>New column ‘block_reason’ to store the message that an administrator sends with a block.
   </td>
  </tr>
  <tr>
   <td>user_info
   </td>
   <td>New columns ‘github_id’, ‘github_token’, ‘github_remember_token’ and ‘has_password’ to handle OAuth logins. New column ‘remember_token’ used by Laravel.
   </td>
  </tr>
  <tr>
   <td>members
   </td>
   <td>New column ‘token’ to handle password recovery.
   </td>
  </tr>
  <tr>
   <td>appeals
   </td>
   <td>New table used for blocked members to appeal their situation.
   </td>
  </tr>
  <tr>
   <td>invitations
   </td>
   <td>New table used for storing invitations to worlds.
   </td>
  </tr>
  <tr>
   <td>notifications
   </td>
   <td>New columns ‘member_id’ and ‘is_request’ to use notifications as friend requests.
   </td>
  </tr>
</table>


New triggers were also added to better maintain the integrity of the data.


<table>
  <tr>
   <td><strong>Trigger name</strong>
   </td>
   <td><strong>Function</strong>
   </td>
  </tr>
  <tr>
   <td>delete_member_projects
   </td>
   <td>Makes a member leave a world’s projects upon leaving said world.
   </td>
  </tr>
  <tr>
   <td>delete_assignee
   </td>
   <td>Makes a member leave a project’s tasks upon leaving said project.
   </td>
  </tr>
  <tr>
   <td>delete_owned_worlds
   </td>
   <td>Deletes worlds owned by a member who deleted their account.
   </td>
  </tr>
</table>


We added new modules


<table>
  <tr>
   <td><strong>M07: Tags</strong>
   </td>
   <td>Web resources related to Tags. Features include creating and deleting tags inside worlds, projects and profiles. 
   </td>
  </tr>
  <tr>
   <td><strong>M08: Notifications</strong>
   </td>
   <td>Web resources related to Notifications. Features include receiving friend requests, task deadline warnings, change of permissions inside worlds and all the events that occur relating to creation, update and deletion of worlds, projects and tasks.
   </td>
  </tr>
</table>


Finally, some new User Stories had to be created for the application to be consistent and make sense:



* US65: See FAQs - low
* US66: Edit FAQs - low
* US67: See Main Features - medium
* US68: Delete Task - low
* US69: Leave Task - low


### **8. Implementation Details**


#### 8.1. Libraries Used



* [Laravel](https://lbaw2314.lbaw.fe.up.pt/), for better server-side management.
* [Tailwind](https://lbaw2314.lbaw.fe.up.pt/), for better css.
* [Pusher](https://lbaw2314.lbaw.fe.up.pt/worlds/1), for better notifications. (Must be logged in to receive notifications) 
* [Laravel Socialite](https://lbaw2314.lbaw.fe.up.pt/login), for authentication with OAuth.
* [SweetAlert2](https://lbaw2314.lbaw.fe.up.pt/members/mcfan_2004), for better alerts. (Must be logged in)


#### 8.2 User Stories


<table>
  <tr>
   <td><strong>US Identifier</strong>
   </td>
   <td><strong>Name</strong>
   </td>
   <td><strong>Module</strong>
   </td>
   <td><strong>Priority</strong>
   </td>
   <td><strong>Team Members</strong>
   </td>
   <td><strong>State</strong>
   </td>
  </tr>
  <tr>
   <td>US01
   </td>
   <td>See Home
   </td>
   <td>M05
   </td>
   <td>high
   </td>
   <td><strong>Isabel Moutinho</strong>, Tiago Cruz
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US02
   </td>
   <td>See About
   </td>
   <td>M05
   </td>
   <td>medium
   </td>
   <td> <strong>HaoChang Fu</strong>, Tiago Cruz
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US03
   </td>
   <td>See Contacts
   </td>
   <td>M05
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>, Tiago Cruz
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US65
   </td>
   <td>See FAQs
   </td>
   <td>M05
   </td>
   <td>low
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US66
   </td>
   <td>Edit FAQs
   </td>
   <td>M05
   </td>
   <td>low
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US67
   </td>
   <td>See Main Features
   </td>
   <td>M05
   </td>
   <td>medium
   </td>
   <td><strong>Tiago Cruz</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US04
   </td>
   <td>Search
<p>
Worlds
   </td>
   <td>M06
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US05
   </td>
   <td>Accept Email Invitation
   </td>
   <td>M01
   </td>
   <td>medium
   </td>
   <td><strong>Tiago Cruz</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US06
   </td>
   <td>Sign-in
   </td>
   <td>M01
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US07
   </td>
   <td>Sign-up
   </td>
   <td>M01
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US08
   </td>
   <td>Recover Password
   </td>
   <td>M01
   </td>
   <td>medium
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US09
   </td>
   <td>OAuth API Sign-In
   </td>
   <td>M01
   </td>
   <td>low
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US10
   </td>
   <td>OAuth API Sign-up
   </td>
   <td>M01
   </td>
   <td>low
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US11
   </td>
   <td>Logout
   </td>
   <td>M01
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US12
   </td>
   <td>Create World
   </td>
   <td>M02
   </td>
   <td>high
   </td>
   <td><strong>Tiago Cruz</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US13
   </td>
   <td>View My Worlds/Projects
   </td>
   <td>M02, M03
   </td>
   <td>high
   </td>
   <td><strong>Tiago Cruz</strong>, Isabel Moutinho
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US14
   </td>
   <td>View Profile
   </td>
   <td>M01
   </td>
   <td>high
   </td>
   <td><strong>Isabel Moutinho</strong>, Afonso Osório, Haochang Fu, Tiago Cruz
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US15
   </td>
   <td>Edit Profile
   </td>
   <td>M01
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>, Tiago Cruz 
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US16
   </td>
   <td>Create Task
   </td>
   <td>M04
   </td>
   <td>high
   </td>
   <td><strong>Tiago Cruz</strong>, Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US17
   </td>
   <td>Manage Tasks
   </td>
   <td>M04
   </td>
   <td>high
   </td>
   <td><strong>Isabel Moutinho</strong>, Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US18
   </td>
   <td>View Task Details
   </td>
   <td>M04
   </td>
   <td>high
   </td>
   <td><strong>Isabel Moutinho</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US19
   </td>
   <td>Complete an Assigned Task
   </td>
   <td>M04
   </td>
   <td>high
   </td>
   <td><strong>Isabel Moutinho</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US20
   </td>
   <td>Search Tasks
   </td>
   <td>M06
   </td>
   <td>high
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US68
   </td>
   <td>Delete Task
   </td>
   <td>M04
   </td>
   <td>medium
   </td>
   <td><strong>Tiago Cruz</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US21
   </td>
   <td>Search Projects
   </td>
   <td>M06
   </td>
   <td>high
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US22
   </td>
   <td>Delete Account
   </td>
   <td>M01
   </td>
   <td>medium
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US23
   </td>
   <td>Mark Worlds/Projects as Favorite
   </td>
   <td>M02, M03
   </td>
   <td>medium
   </td>
   <td><strong>Isabel Moutinho</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US24
   </td>
   <td>Assign Tasks
   </td>
   <td>M04
   </td>
   <td>medium
   </td>
   <td><strong>Isabel Moutinho</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US25
   </td>
   <td>Comment on Task
   </td>
   <td>M04
   </td>
   <td>medium
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US69
   </td>
   <td>Leave Task
   </td>
   <td>M04
   </td>
   <td>medium
   </td>
   <td><strong>Isabel Moutinho</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US26
   </td>
   <td>Edit Comments
   </td>
   <td>M02,M03,M04
   </td>
   <td>medium
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US27
   </td>
   <td>Leave World/Project
   </td>
   <td>M02, M03
   </td>
   <td>medium
   </td>
   <td><strong>Tiago Cruz</strong>, Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US28
   </td>
   <td>View Project Team
   </td>
   <td>M03
   </td>
   <td>medium
   </td>
   <td><strong>Isabel Moutinho</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US29
   </td>
   <td>View Team Members Profiles
   </td>
   <td>M01
   </td>
   <td>medium
   </td>
   <td><strong>Isabel Moutinho</strong>, Tiago Cruz, Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US30
   </td>
   <td>View Notifications
   </td>
   <td>M08
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>, Isabel Moutinho
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US31
   </td>
   <td>Task Assigned Notification
   </td>
   <td>M08
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US32
   </td>
   <td>Task Deadline Notification
   </td>
   <td>M08
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu, </strong>Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US33
   </td>
   <td>Friend List
   </td>
   <td>M01
   </td>
   <td>low
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US34
   </td>
   <td>View World Timeline
   </td>
   <td>M02
   </td>
   <td>low
   </td>
   <td>Afonso Osório, HaoChang Fu, Isabel Moutinho, Tiago Cruz
   </td>
   <td>0%
   </td>
  </tr>
  <tr>
   <td>US35
   </td>
   <td>Comment on World Forum
   </td>
   <td>M02
   </td>
   <td>low
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US36
   </td>
   <td>Add Tags to my Profile
   </td>
   <td>M07
   </td>
   <td>low
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US37
   </td>
   <td>Create Project
   </td>
   <td>M03
   </td>
   <td>high
   </td>
   <td><strong>Tiago Cruz</strong>, Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US38
   </td>
   <td>Delete Project
   </td>
   <td>M03
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US39
   </td>
   <td>Assign Project Leader and Members
   </td>
   <td>M03
   </td>
   <td>high
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US40
   </td>
   <td>Invite new members
   </td>
   <td>M02
   </td>
   <td>high
   </td>
   <td><strong>Tiago Cruz</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US41
   </td>
   <td>Assign new World Administrators
   </td>
   <td>M02
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US42
   </td>
   <td>Remove World member
   </td>
   <td>M02
   </td>
   <td>medium
   </td>
   <td><strong>Tiago Cruz</strong>, Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US43
   </td>
   <td>New Member Notification
   </td>
   <td>M08
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US44
   </td>
   <td>Demote a Project Leader
   </td>
   <td>M03
   </td>
   <td>low
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US45
   </td>
   <td>Add Tags to my World
   </td>
   <td>M07
   </td>
   <td>low
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US46
   </td>
   <td>Add User to Project
   </td>
   <td>M03
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US47
   </td>
   <td>Assign New Project Leader
   </td>
   <td>M03
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US48
   </td>
   <td>Edit Project Details
   </td>
   <td>M03
   </td>
   <td>medium
   </td>
   <td><strong>Isabel Moutinho</strong>, Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US49
   </td>
   <td>Remove Project Member
   </td>
   <td>M03
   </td>
   <td>medium
   </td>
   <td><strong>Tiago Cruz</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US50
   </td>
   <td>Archive Project
   </td>
   <td>M03
   </td>
   <td>medium
   </td>
   <td><strong>Isabel Moutinho</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US51
   </td>
   <td>Task Finished Notification
   </td>
   <td>M08
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US52
   </td>
   <td>Add Tags to Project
   </td>
   <td>M07
   </td>
   <td>low
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US53
   </td>
   <td>Pass supreme ownership
   </td>
   <td>M02
   </td>
   <td>medium
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US54
   </td>
   <td>Demote World Administrator
   </td>
   <td>M02
   </td>
   <td>medium
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US55
   </td>
   <td>Delete World for World Admin
   </td>
   <td>M02
   </td>
   <td>low
   </td>
   <td><strong>HaoChang Fu</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US56
   </td>
   <td>Browse Users
   </td>
   <td>M01
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US57
   </td>
   <td>Edit Users
   </td>
   <td>M05
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>, Tiago Cruz
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US58
   </td>
   <td>Create Users
   </td>
   <td>M05
   </td>
   <td>high
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US59
   </td>
   <td>Browse Worlds
   </td>
   <td>M02
   </td>
   <td>medium
   </td>
   <td><strong>Tiago Cruz</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US60
   </td>
   <td>View World Details
   </td>
   <td>M02
   </td>
   <td>medium
   </td>
   <td><strong>Isabel Moutinho</strong>, Afonso Osório
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US61
   </td>
   <td>Block Users
   </td>
   <td>M05
   </td>
   <td>medium
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US62
   </td>
   <td>Unblock Users
   </td>
   <td>M05
   </td>
   <td>medium
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US63
   </td>
   <td>Delete User Accounts
   </td>
   <td>M05
   </td>
   <td>medium
   </td>
   <td><strong>Afonso Osório</strong>
   </td>
   <td>100%
   </td>
  </tr>
  <tr>
   <td>US64
   </td>
   <td>Delete Worlds for admins
   </td>
   <td>M05
   </td>
   <td>medium
   </td>
   <td><strong>Tiago Cruz</strong>
   </td>
   <td>100%
   </td>
  </tr>
</table>



## **A10: Presentation**


### **1. Product presentation**

MineMax is a project management website with a Minecraft theme, aiming to ease the management of worlds and all the projects that happen inside.

Now you don't have to worry about those unfinished projects you and your friends had planned due to messy organization. You can even create profiles based on your Minecraft skin head using your Minecraft username! Feel free to create worlds where you can add projects and assign tasks in them. Invite members to your world just like in Minecraft and have fun together!

URL to the product:[ http://lbawYYgg.lbaw.fe.up.pt](http://lbawYYgg.lbaw.fe.up.pt)


### **2. Video presentation**

![image8](uploads/b349c23985ca0ffdcd5444177c6ea70f/image6.png)


[Link to the video](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2314/-/blob/main/docs/lbaw2314.mp4)


## **Revision history**

No changes made to the document yet , 21/12/2023

GROUP2314, 21/12/2023



* Afonso Osório, [up202108700@up.pt](mailto:up202108700@up.pt) 
* HaoChang Fu, [up202108730@up.pt](mailto:up202108730@up.pt) 
* Isabel Moutinho, [up202108767@up.pt](mailto:up202108767@up.pt) (editor)
* Tiago Cruz, [up202108810@up.pt](mailto:up202108810@up.pt) 

