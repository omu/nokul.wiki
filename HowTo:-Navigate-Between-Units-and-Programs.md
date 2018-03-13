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

<pre>
Ondokuz Mayıs Üniversitesi [University]
    19 Mayıs Samsun Devlet Konservatuvarı [Academy]
        Müzik Bölümü [Department]
            Geleneksel Türk Müzikleri Anabilim Dalı [ScienceDiscipline]
            Kompozisyon ve Orkestra Şefliği Anasanat Dalı [ArtDiscipline]
            Üflemeli ve Vurmalı Çalgılar Anasanat Dalı [ArtDiscipline]
        Sahne Sanatları Bölümü [Department]
            Bale Anasanat Dalı [ArtDiscipline]
            Opera Anasanat Dalı [ArtDiscipline]
</pre>

You can navigate your way between departments with `parent`, `root`, `ancestors`, `children`, `siblings`, `subtree` and `descendants` methods.

### parent

```ruby
ArtDiscipline.find(56).parent
```

`parent` will return you:

<pre>
Ondokuz Mayıs Üniversitesi [University]
    19 Mayıs Samsun Devlet Konservatuvarı [Academy]
        Müzik Bölümü [Department]
            Geleneksel Türk Müzikleri Anabilim Dalı [ScienceDiscipline]
            Kompozisyon ve Orkestra Şefliği Anasanat Dalı [ArtDiscipline]
            Üflemeli ve Vurmalı Çalgılar Anasanat Dalı [ArtDiscipline]
        <b>Sahne Sanatları Bölümü</b> [Department]
            Bale Anasanat Dalı [ArtDiscipline]
            <i>Opera Anasanat Dalı</i> [ArtDiscipline]
</pre>

### root

```ruby
ArtDiscipline.find(56).root
```

will return you:

<pre>
Ondokuz Mayıs Üniversitesi [University]
    <b>19 Mayıs Samsun Devlet Konservatuvarı</b> [Academy]
        Müzik Bölümü [Department]
            Geleneksel Türk Müzikleri Anabilim Dalı [ScienceDiscipline]
            Kompozisyon ve Orkestra Şefliği Anasanat Dalı [ArtDiscipline]
            Üflemeli ve Vurmalı Çalgılar Anasanat Dalı [ArtDiscipline]
        Sahne Sanatları Bölümü [Department]
            Bale Anasanat Dalı [ArtDiscipline]
            <i>Opera Anasanat Dalı</i> [ArtDiscipline]
</pre>

### ancestors

```ruby
ArtDiscipline.find(56).root
```

will return you an array of parents:

<pre>
Ondokuz Mayıs Üniversitesi [University]
    <b>19 Mayıs Samsun Devlet Konservatuvarı</b> [Academy]
        Müzik Bölümü [Department]
            Geleneksel Türk Müzikleri Anabilim Dalı [ScienceDiscipline]
            Kompozisyon ve Orkestra Şefliği Anasanat Dalı [ArtDiscipline]
            Üflemeli ve Vurmalı Çalgılar Anasanat Dalı [ArtDiscipline]
        <b>Sahne Sanatları Bölümü</b> [Department]
            Bale Anasanat Dalı [ArtDiscipline]
            <i>Opera Anasanat Dalı</i> [ArtDiscipline]
</pre>

### children

```ruby
Academy.find(43).children
```

will return you an array of childrens:

<pre>
Ondokuz Mayıs Üniversitesi [University]
    <i>19 Mayıs Samsun Devlet Konservatuvarı</i> [Academy]
        <b>Müzik Bölümü</b> [Department]
            Geleneksel Türk Müzikleri Anabilim Dalı [ScienceDiscipline]
            Kompozisyon ve Orkestra Şefliği Anasanat Dalı [ArtDiscipline]
            Üflemeli ve Vurmalı Çalgılar Anasanat Dalı [ArtDiscipline]
        <b>Sahne Sanatları Bölümü</b> [Department]
            Bale Anasanat Dalı [ArtDiscipline]
            Opera Anasanat Dalı [ArtDiscipline]
</pre>

### siblings

```ruby
ArtDiscipline.find(56).siblings
```

will return you an array of siblings:

<pre>
Ondokuz Mayıs Üniversitesi [University]
    19 Mayıs Samsun Devlet Konservatuvarı [Academy]
        Müzik Bölümü [Department]
            Geleneksel Türk Müzikleri Anabilim Dalı [ScienceDiscipline]
            Kompozisyon ve Orkestra Şefliği Anasanat Dalı [ArtDiscipline]
            Üflemeli ve Vurmalı Çalgılar Anasanat Dalı [ArtDiscipline]
        Sahne Sanatları Bölümü [Department]
            <b>Bale Anasanat Dalı</b> [ArtDiscipline]
            <i>Opera Anasanat Dalı</i> [ArtDiscipline]
</pre>

### subtree

### descendants