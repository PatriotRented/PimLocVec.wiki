Welcome to the PimLocVec wiki!

# Padrões de código

  O padrão de desenvolvimento deve ser realizado com Orientação a Objetos (OO) o máximo possível levando em consideração que o framework .Net foi desenvolvido para que as linguagens respeite orientação em objetos. 

Sempre comentar os códigos gerados principalmente partes críticas ou complexas. 

Não utilizar nomes que conflitam com nomes utilizados no Framework .Net (ver em referências C# Keywords) 

  * Padrões de Nomenclaturas


       **Nomenclatura para Assemblies e DLLs**

             DLLs geradas devem obedecer a seguinte nomenclatura: 

               <Compania>.<Componente>.dll 

               <Compania> = Nome da empresa 

               <Componente> = Nome do produto ou componente utilizado 
                             (geralmente leva o nome do projeto no Visual Studio).


        **Nomenclatura de Namespaces**

              Usar sempre o nome da empesa seguido do produto ou tecnologia. 

                <Compania>.(<Produto>|<Tecnologia>) 

                Cuidar com nomes que possam conflitar com namespaces do framework .net.


        **Nomenclatura para projetos do Visual Studio**

             Na nomeclatura dos projetos vamos seguir algumas regras: 

                1. Não criar itens dentro de uma Solution com o mesmo nome da Solution 
                   porque o VS não saberá  quando estamos nos referindo ao rootnamespaces
                   e poderá gerar erros. 

                2. Os nomes de projetos devem ser criados contendo o prefixo da Empresa (PIM) 
                        mais o nome da empresa cliente (Patriot) e mais 
                        o nome do projeto (Nome do seu projeto): <Empresa><Cliente><Projeto> 

                o Exemplos:
                    Pim.Patriot.CadVeiculoWeb

                 O importante é ser um nome bem explicativo, que dê para bater o olhe e ser facilmente identificado. 

         **Declaração de classes, estruturas e intefaces**

            Devemos seguir as seguintes regras:

              1. Utilizar notação Pascal Case¹. 
                  (primeira letra de cada palavra MAIUSCULA exemplo PedroPauloBonitão assim :P)

              2. Não utilizar prefixos em inicio de nomes principalmente o “C”. 

              3. Não criar classes com nomes que possam conflitar com classes do framework .net. 

              4. As classes devem ser declaradas com o nome do objeto que ela representa. 

         **Parâmetros**
             Os nome de parâmetros devem seguir os seguinte exemplo "_parametroNome"

        Nomenclatura de objetos

Ao adicionar algum objeto para alguma interface de usuário (UI) que podem ser tanto web como desktop devemos observar as nomenclaturas das seguintes tabelas: 

Windows Forms, WPF 

Tabela de nomenclaturas:



Objetos (componentes)
 
Prefixo
 
Exemplo
 

Form
 
frm
 
frmFileOpen
 

UserControl
 
usc
 
uscLogin
 

TextBox
 
txt 
 
txtGetText
 

Label
 
lbl 
 
lblTitle
 

ComboBox
 
cbo
 
cboCity
 

Image
 
img 
 
imgIcon
 

Picturebox
 
pic 
 
picHeader
 

Grid
 
grd 
 
grdPrices
 

GridView
 
grv 
 
grvClients
 

Radio Button
 
rbt
 
rbtRequerid
 

LinkLabel
 
lkl
 
lklSite
 

CheckBox
 
chk
 
chkSex
 

ListBox
 
lst
 
lstPrices
 

Button
 
btn
 
btnClientSave
 

TreeView
 
trv 
 
trvMenu
 

DropDownList
 
Ddl
 
ddlVendedores
 

WebPages, WebParts, WebForms



Objetos (Componentes)
 
Prefixo
 
Exemplo
 

WebForm info
 
Inf
 
[tela]_info.aspx
 

WebForm cadastro
 
reg
 
[tela]_cadastro.aspx
 

WebForm editar
 
edt
 
[tela]_editar.aspx
 

WebForm report
 
rpt
 
[tela]_report.aspx
 

WebForm search
 
src
 
[tela]_pesquisa.aspx
 

WebUserControl
 
wuc
 
wucLogin
 

TextBox
 
txt
 
txtClientName
 

Label
 
lbl 
 
lblClientName
 

Button
 
btn 
 
btnClientSave
 

DropDownList
 
ddl
 
ddlClients
 

CheckBox
 
chk
 
chkIsClient
 

LinkButton
 
lnk
 
lnkSite
 

ImageButton
 
imb
 
imbClientSave
 

Hyperlink
 
hlk
 
hlkSite
 

ListBox
 
lst
 
lstPrices
 

CheckBoxList
 
cbl 
 
cblPhones
 

RadioButton
 
rbt
 
rbtSelect
 

RagionButtonList
 
rbl 
 
rblAuthors
 

Image
 
img 
 
imgIcon
 

Panel
 
pnl 
 
pnlActions
 

Grid
 
grd 
 
grdClients
 

GridView
 
grv 
 
grvClients
 

DataList
 
dtl 
 
dtlClients
 

WebPart
 
Wp
 
wpVisualizaClientes
 

Outros componentes



Objetos (Componentes)
 
Prefixo
 
Exemplo
 

Relatórios
 
rpt
 
rptVendasMensais
 

Folha de estilos
 
css
 
cssSite
 

XML
 
xml
 
xmlArquivo
 

DataSet
 
Dts
 
dtsUsuarios
 

Table
 
Tbl
 
tblCadastro
 

Nomenclatura em banco de dados

Todos os componentes de banco de dados devem seguir as denotações aqui descritas.


Base de dados

v Utilizar o prefixo db em minúsculo e depois o nome do banco relacionado ao nome do projeto a que ele se destina. 

o Exemplos: 

dbMicrosoftVisualStudio
dbMicrosoftExcel



Stored Procedures

v As Stored Procedures rebem nomenclatura com notação Pascal Case com o prefixo inicial SP (Uppercase) mais o prefixo que demonstra o tipo de TRANSACT-SQL (insert, update, delete, select) mais underscore e mais a entidade ao qual se destina.
OBS: O uso do ”SEL” destina-se para simples consultas utilizado o TRANSACT-SQL select e sempre seguido da Entidade a qual se destina. 

o Exemplos: 

SPSel_Avaliacoes
SPIns_Avaliacoes
SPUpd_Avaliacoes
SPDel_Avaliacoes 

v Para Procedures com consultas complexas que utilizam vários tipos de TRANSACT-SQL é utilizado o segundo prefixo como Get mais underscore mais a funcionalidade a qual se destina. 

o Exemplo:
SPGet_AvaliocoesGerais 

v Para Procedures que irão retornar dados para um relatório é utilizado o segundo prefixo como List. 

o Exemplo:
SPList_AvaliacoesPorUsuario 

v As Stored Procedures devem receber comentários em seu cabeçalho conforme exemplo:
clip_image032 

v Comentários devem ser inseridos em meio à procedures para descrever suas funcionalidades.


Índices

v Índices de banco de dados devem receber o prefixo “IX_” mais o nome do campo concatenado com o nome da entidade. 

o Exemplo: IX_nomeAvaliacoes 

v Quando o índice for uma chave primária deverá receber o prefixo “PK_” mais o nome da entidade. 

o Exemplo: PK_Avaliacoes


Functions

v As functions devem receber o prefixo “fn_” (Camel case) mais o nome da funcionalidade a qual se destina. 

o Exemplo: fn_BuscaQtdFuncionarios 


        Bibliografia: https://devluciano.wordpress.com/tag/padroes-de-nomenclaturas-c/

## Glossário

    ###Pascal Case ¹

         Primeira letra do identificador e primeira letra de cada palavra concatenada em maiúsculo. 

         Exemplo: BackColor

    ###Camel Case ²

          Primeira letra em minúsculo e cada palavra concatenada em maiúsculo. 

          Exemplo: backColor

   ### Uppercase ³

          Todas as letras iniciais são maiúsculas, quando separadas. 

          Exemplo: System.IO, System.Web.UI 
