# Unit and Program Model Structure

`Unit` model uses `Single Table Inheritance (STI)` and [ancestry](https://github.com/stefankroes/ancestry) together. `Program` model uses `Single Table Inheritance (STI)`.

**Children classes of Unit model** can be listed as follows:

- Faculty
- Institute
- VocationalSchool
- Academy
- Department
- ScienceDiscipline
- ArtDiscipline
- InterdisciplinaryDiscipline
- Discipline
- Rectorship
- ResearchCenter

**Children classes of Program model** can be listed as follows:

- UndergraduateProgram
- MasterProgram
- DoctoralProgram
- InterdisciplinaryMasterProgram
- InterdisciplinaryDoctoralProgram
- ProficiencyInArtProgram

## Navigating Between Units

- Returns **all units** (faculties, departments, disciplines, everything) of a university:

```ruby
University.last.units
```

- Returns **all faculties** of a university:

```ruby
University.last.faculties
```

- Same logic can be applied to other departments:

```ruby
University.last.faculties
University.last.departments
University.last.research_centers
University.last.disciplines
...
```

- Or you can directly communicate with children classes such as Faculty and Department:

```ruby
Faculty.all
ResearchCenter.find_by(yoksis_id: 12345)
Department.find_by(status: 1)
VocationalSchool.last
...
```

Here is a tree-like department structure:

```
Ondokuz Mayıs Üniversitesi [University]
    19 Mayıs Samsun Devlet Konservatuvarı [Academy]
        Müzik Bölümü [Department]
            Geleneksel Türk Müzikleri Anabilim Dalı [ScienceDiscipline]
            Kompozisyon ve Orkestra Şefliği Anasanat Dalı [ArtDiscipline]
            Üflemeli ve Vurmalı Çalgılar Anasanat Dalı [ArtDiscipline]
        Müzikoloji Bölümü [Department]
            Geleneksel ve Modal Müzik Anasanat Dalı [ArtDiscipline]
            Genel Müzikoloji Anasanat Dalı [ArtDiscipline]
        Sahne Sanatları Bölümü [Department]
            Bale Anasanat Dalı [ArtDiscipline]
            Opera Anasanat Dalı [ArtDiscipline]
```

You can navigate your way between departments with `parent`, `root`, `ancestors`, `children`, `siblings`, `subtree` and `descendants` methods.

### parent

Let's take a look to **Opera Anasanat Dalı**.

```ruby
ArtDiscipline.find(56).parent
```

`parent` will return you **Sahne Sanatları Bölümü**.

### root

```ruby
ArtDiscipline.find(56).root
```

will return you **19 Mayıs Samsun Devlet Konservatuvarı**.

### ancestors

```ruby
ArtDiscipline.find(56).root
```

will return you an array of parents:

```
19 Mayıs Samsun Devlet Konservatuvarı
    Sahne Sanatları Bölümü
```

### children

Let's take a look to **19 Mayıs Samsun Devlet Konservatuvarı**.

```ruby
Academy.find(43).children
```

will return you an array of childrens:

<pre>
Ondokuz Mayıs Üniversitesi [University]
   19 Mayıs Samsun Devlet Konservatuvarı [Academy]
       <b>Müzik Bölümü [Department]</b>
       <b>Müzikoloji Bölümü [Department]</b>
       <b>Sahne Sanatları Bölümü [Department]</b>
</pre>