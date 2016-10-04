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
