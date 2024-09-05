# Objetivo

Este registro de telas serve como material didático para uma tarefa da disciplina de Engenharia de Requisitos da Escola Politécnica da PUCRS, em uma aula do 23/10/2024. As telas podem auxiliar na engenharia reversa de requisitos, em complemento ao código-fonte do sistema.

# Método
As telas foram capturadas com um usuário autenticado no sistema em operação. Os dados capturados refletem informações públicas e disponíveis a determinados alunos e professores da PUCRS.

# Navegação Inicial

A primeira tela da navegação permite consulta às alocações para os próximos períodos do dia.

## DefaultPage

A tela inicial (DefaultPage) do sistema apresenta as alocações (reservas) de recursos nos próximos horários, a partir da data e hora correntes. A mesma tela permite a entrada no sistema para acesso às demais funções.

<figure>
  <img width="1103" alt="image" src="https://github.com/user-attachments/assets/a9614865-071b-4a19-9e9c-862086a71f32" alt="DefaultPage with next allocations for this day and time on bottom, login panel on top, repository and about links on footer"/>
  <figcaption>DefaultPage com próximos eventos do dia e painel de autenticação</figcaption>
</figure>


## SelectClassPage

Quando autenticado na DefaultPage, o usuário navega para a página de seleção de turma (SelectClassPage).

<img width="1143" alt="image" src="https://github.com/user-attachments/assets/6e337331-cb2b-4880-b220-285bbaa22209">
(SelectClassPage)


Na SelectClassPage o usuário pode ter acesso às suas turmas, aos eventos e às consultas.

Essas três áreas do menu lateral e outros dois elementos aparecem em todas as páginas autenticadas. 


Cada página apresenta o mesmo rodapé da DefaultPage, com acesso às páginas no Github, tanto o repositório como a wiki de informações sobre o sistema. 

Duas opções no lado direito superior oferecem acesso ao manual do sistema e também permitem ao usuário sair do sistema, retornando à DefaultPage.

No menu lateral o usuário pode ter acesso a uma página de troca de senha. Nota: acredito que essa opção não esteja mais funcionando após a autenticação integrada com o Windows!


# Turmas

O sistema apresenta dois estados: elaboração do planejamento acadêmico e execução do planejamento acadêmico.

No caso da elaboração do planejamento acadêmico, são atualizados os cadastros de professores e turmas do semestre. Os professores realizam o planejamento de cada turma e aguardam a distribuição de recursos solicitados. Nesta etapa, os recursos são selecionados por tipo (ex. Laboratório, Projetor). Neste momento, é realizada uma solicitação de recurso. Após todas as solicitações terem sido registradas, os recursos são distribuídos. Nem todas as solicitações podem ser contempladas.

As telas a seguir são da execução do planejamento acadêmico, no decorrer de um semestre. Neste caso, as reservas já foram divulgadas e são realizados o acompanhamento do plano e ajustes.
 Nesta etapa, os recursos são selecionados por instância (ex. Laboratório 309, Notebook 01). Neste caso a reserva obtida é válida imediatamente.

## EditClassPage

Esta tela é a principal tela do sistema. O motivo do sistema existir é permitir o planejamento do uso de recursos ao longo do semestre. Antes do início de cada semestre, o sistema permite a solicitação de reserva de recursos. Mais tarde, ao longo do semestre, esta tela permite alterar o planejamento das aulas, liberar e alocar recursos, solicitar trocas e transferir recursos diretamente para outros usuários.

<img width="1320" alt="image" src="https://github.com/user-attachments/assets/55d902c1-0efe-4d4d-bb07-f0de88442fb1">
(EditClassPage)

O sistema apresenta dez atividades diferentes. As atividades mais importantes são as avaliações.
 
<img width="649" alt="image" src="https://github.com/user-attachments/assets/cb945724-bdd7-4db5-93c2-aedd06e38273">
(Detalhe da EditClassPage, tipos de atividades)

Os recursos computacionais são agrupados por tipo. A sala de aula laboratório é o tipo mais importante.

<img width="894" alt="image" src="https://github.com/user-attachments/assets/d30a9530-a604-4fd1-85ce-35e14b56ea7a">

Se um recurso está reservado, ele pode ser liberado, transferido ou trocado por outro recurso.

A transferência é realizada diretamente para outro professor, mantendo data e horário. Utilizado quando um professor solicita um recurso que não foi concedido inicialmente. Ao longo do semestre ocorrem ajustes deste tipo com baixa frequência. Liberar um recurso pode causar a situação de que um professor diferente do solicitante obtenha o recurso. 

<img width="900" alt="image" src="https://github.com/user-attachments/assets/3da90dd1-00a1-4c3a-9f7a-b14386537820">

A troca de recurso é realizada diretamente sobre outro recurso reservado por outro professor. Utilizado quando um professor deseja manter salas contíguas ou no mesmo andar de outra atividade.

<img width="1042" alt="image" src="https://github.com/user-attachments/assets/6d48b944-04e6-4635-9010-cd351d535015">

As opções de compartilhar calendário permitem a integração com sistemas de agendas de compromisso. Todo o planejamento é exportado em um formato que pode manter um vínculo com o OpenSARC, de forma que mudanças no planejamento sejam refletidas, ou somente copiados, de forma que a exportação deve ser refeita para refletir alterações.

![image](https://github.com/user-attachments/assets/c70ebc64-d751-4f63-8f47-9f8a0f9bcc02)

<img width="942" alt="image" src="https://github.com/user-attachments/assets/42011e38-bc5a-4604-ac51-dab33464f4f3">

Nota: Janela não pode ser redimensionada, exceto maximizar. 




## ChangePasswordPage

Esta tela permite que o usuário altere sua própria senha.

<img width="1320" alt="image" src="https://github.com/user-attachments/assets/3d0302e3-9aa8-434c-ae5a-936eb6730532">

# Eventos

## AddEventPage

Esta tela permite que o usuário registre um evento que necessita de recursos, quando o evento ocorre fora do horário de uma aula, por exemplo, uma banca de trabalho de conclusão.

<img width="1320" alt="image" src="https://github.com/user-attachments/assets/8003bbcd-6477-4c38-9b8a-9b7e2722910c">

Cadastrar evento

<img width="804" alt="image" src="https://github.com/user-attachments/assets/80834593-92f2-4267-8560-7f04229fd483">

<img width="1319" alt="image" src="https://github.com/user-attachments/assets/62938935-e7aa-4713-9d86-cf82d1f8f121">

<img width="1319" alt="image" src="https://github.com/user-attachments/assets/a43450a7-a882-4145-9974-1cb745a670db">

<img width="1319" alt="image" src="https://github.com/user-attachments/assets/6bd9b200-4826-4a53-945c-3621c640d6b3">

<img width="1319" alt="image" src="https://github.com/user-attachments/assets/5835eee5-7645-4f8f-94c7-4ed799e68d33">

<img width="686" alt="image" src="https://github.com/user-attachments/assets/d7bd81dd-3108-4d2e-9729-a49b4c1bc0a4">

<img width="462" alt="image" src="https://github.com/user-attachments/assets/149d88a0-774d-4b74-a620-ae47ccf32fc6">

<img width="512" alt="image" src="https://github.com/user-attachments/assets/c990d51d-12ac-4b16-aed0-4c04417f9ead">

<img width="462" alt="image" src="https://github.com/user-attachments/assets/51168402-7313-48ae-88b3-0a8469c25db8">

<img width="1319" alt="image" src="https://github.com/user-attachments/assets/0e3d4abf-89ba-4bac-bdd7-0f1c0e5a802b">

<img width="1319" alt="image" src="https://github.com/user-attachments/assets/e655b8d8-bf82-4151-bedd-40543566c24a">

<img width="1433" alt="image" src="https://github.com/user-attachments/assets/83fe835d-7bb5-45a6-a8d5-df9e0556dfc4">

## ListEventsPage

<img width="931" alt="image" src="https://github.com/user-attachments/assets/b35c6e1e-9ce8-48e1-9434-9e6cc0b1775a">

## ListFutureEventsPage

<img width="932" alt="image" src="https://github.com/user-attachments/assets/4059c289-eea8-4552-96a9-6b560a2b3a3d">

# Queries

<img width="932" alt="image" src="https://github.com/user-attachments/assets/6fd1683e-1200-4e63-8241-6434d0348291">


<img width="1034" alt="image" src="https://github.com/user-attachments/assets/29dba2df-1a5e-47f1-8f24-531ac1215d0c">


<img width="1034" alt="image" src="https://github.com/user-attachments/assets/4f32f502-7f6e-49c5-a2f5-af37cca116a7">


<img width="1293" alt="image" src="https://github.com/user-attachments/assets/9e6fb7d0-03f9-472d-8cb9-b1d8427b6c5f">

<img width="1293" alt="image" src="https://github.com/user-attachments/assets/af85e0ea-4381-4960-bb5e-4138abcfdaae">

<img width="1293" alt="image" src="https://github.com/user-attachments/assets/f987263d-e0c8-4fec-a158-cf59d25a749b">

<img width="1293" alt="image" src="https://github.com/user-attachments/assets/6f1bcf16-9d8b-4d0d-97b4-4dd5b44a5248">

Nota: Possível falha na consulta, LabCG está alocado, mas não aparece na consulta!


<img width="1172" alt="image" src="https://github.com/user-attachments/assets/f7534073-a7e0-44db-83f4-23bd3fd8ddbc">


<img width="1172" alt="image" src="https://github.com/user-attachments/assets/a3561a71-c098-418f-8bf9-767b46d33264">

<img width="1172" alt="image" src="https://github.com/user-attachments/assets/ec8431d9-da4f-4a8d-8f54-409c63e8ec62">

Note: Possível falha. A consulta não retorna resultados quando uma data é selecionada. 


<img width="921" alt="image" src="https://github.com/user-attachments/assets/e636f1aa-9fe4-4fe8-a7d1-9aadd0922dbc">

Capturar telas de eventos, trocas e transferências.

## ExportPage

Ao menos uma segunda tela (ExportPage) está disponível sem uso das credenciais de usuário. A tela de exportação permite que um usuário divulgue o cronograma de uma turma para consulta. O cronograma refletirá qualquer mudança realizada ao longo do andamento do semestre.

<img width="1114" alt="image" src="https://github.com/user-attachments/assets/2f55641a-4156-420b-bb56-f80f3c7ec387">



