```mermaid
    flowchart TD
      subgraph Login page
        A(Login page)-->B(Home page)
        A-->C(Registration Page)
        C-->A(Login Page)
        
      end
        
```
```mermaid
    flowchart TD
      subgraph Student module
        A(Home Page)-->B(Profile - Student Information)
        
      end
      subgraph Student List
        B-->C(Student list)
        C-->D(Results)
      end
        D-->E(End)


```

```mermaid
    flowchart TD
      subgraph Adviser module
        A(Login Page)-->B(Dashboard - Information)
        
      end
      subgraph Table module
        B-->C(Input of Student grade list)
        C-->D(Results)
      end
        D-->E(End)

```