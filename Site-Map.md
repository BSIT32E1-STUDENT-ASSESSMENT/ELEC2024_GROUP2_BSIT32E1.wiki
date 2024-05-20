```mermaid
    flowchart TD
      subgraph First
        A(Login page)-->B(Home)
        A-->C(Registration Page)
        C-->A(Login Page)
        
      end
        
```
```mermaid
    flowchart TD
      subgraph First
        A(Home Page -Introduction)-->B(Form - Input Grades)
        
      end
      subgraph Second
        A(Home)-->C(Profile - Student Information)
        B-->D(List of Subjects)
        D-->G(Recommendations of Strands)
      end
      subgraph Third
        B-->F(Result - Suggestion Strand)
        C-->F(Result - Suggestion Strand)
        
      end
        F-->E(End)

```