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
discipline = ArtDiscipline.find(56) # Opera Anasanat Dalı
discipline.parent
```

will return the parent unit:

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
discipline = ArtDiscipline.find(56) # Opera Anasanat Dalı
discipline.root
```

will return the root unit:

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
discipline = ArtDiscipline.find(56) # Opera Anasanat Dalı
discipline.ancestors
```

will return an array of parents:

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
academy = Academy.find(43) # 19 Mayıs Samsun Devlet Konservatuvarı
academy.children
```

will return an array of children:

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
discipline = ArtDiscipline.find(56) # Opera Anasanat Dalı
discipline.siblings
```

will return an array of siblings:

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

```ruby
academy = Academy.find(43) # 19 Mayıs Samsun Devlet Konservatuvarı
academy.subtree
```

will return an array of sub-units, **including** the main unit:

<pre>
Ondokuz Mayıs Üniversitesi [University]
    <i><b>19 Mayıs Samsun Devlet Konservatuvarı</i></b> [Academy]
        <b>Müzik Bölümü</b> [Department]
            <b>Geleneksel Türk Müzikleri Anabilim Dalı</b> [ScienceDiscipline]
            <b>Kompozisyon ve Orkestra Şefliği Anasanat Dalı</b> [ArtDiscipline]
            <b>Üflemeli ve Vurmalı Çalgılar Anasanat Dalı</b> [ArtDiscipline]
        <b>Sahne Sanatları Bölümü</b> [Department]
            <b>Bale Anasanat Dalı</b> [ArtDiscipline]
            <b>Opera Anasanat Dalı</b> [ArtDiscipline]
</pre>

### descendants

```ruby
academy = Academy.find(43) # 19 Mayıs Samsun Devlet Konservatuvarı
academy.subtree
```

will return an array of sub-units, **exluding** the main unit:

<pre>
Ondokuz Mayıs Üniversitesi [University]
    <i>19 Mayıs Samsun Devlet Konservatuvarı</i> [Academy]
        <b>Müzik Bölümü</b> [Department]
            <b>Geleneksel Türk Müzikleri Anabilim Dalı</b> [ScienceDiscipline]
            <b>Kompozisyon ve Orkestra Şefliği Anasanat Dalı</b> [ArtDiscipline]
            <b>Üflemeli ve Vurmalı Çalgılar Anasanat Dalı</b> [ArtDiscipline]
        <b>Sahne Sanatları Bölümü</b> [Department]
            <b>Bale Anasanat Dalı</b> [ArtDiscipline]
            <b>Opera Anasanat Dalı</b> [ArtDiscipline]
</pre>

See [ancestry document]( for more details and other helpers.

## Navigating Between Units and Programs

- Returns **all programs** of an institute:

```ruby
Faculty.find(158).programs
```

- Returns **all doctoral programs** of an institute:

```ruby
Institute.last.doctoral_programs
```

- Returns **all undergraduate programs** of a faculty:

```ruby
Faculty.find(158).undergraduate_programs
```

- Or you can directly communicate with children classes such as Faculty and Department:

```ruby
Department.find_by(status: 1).master_programs
VocationalSchool.last.undergraduate_programs
...
```

- Here is a tree-like department structure:

<pre>
Fen Bilimleri Enstitüsü
    Adli Bilimler [MasterProgram]
    Bahçe Bitkileri [DoctoralProgram]
Eğitim Fakültesi
    Bilgisayar ve Öğretim Teknolojileri Eğitimi Bölümü [Department]
        Bilgisayar ve Öğretim Teknolojileri Eğitimi Anabilim Dalı [ScienceDiscipline]
            Bilgisayar ve Öğretim Teknolojileri Öğretmenliği Programı [UndergraduateProgram]
    Matematik ve Fen Bilimleri Eğitimi Bölümü [Department]
        Biyoloji Öğretmenliği Programı [UndergraduateProgram]
</pre>

```ruby
Institute.find(200).programs
```

will return:

<pre>
<i>Fen Bilimleri Enstitüsü</i>
    <b>Adli Bilimler</b> [MasterProgram]
    <b>Bahçe Bitkileri</b> [DoctoralProgram]
</pre>

```ruby
Institute.find(200).master_programs
```

will return:

<pre>
<i>Fen Bilimleri Enstitüsü</i>
    <b>Adli Bilimler</b> [MasterProgram]
</pre>

```ruby
Department.find(159).programs
```

will return:

<pre>
Eğitim Fakültesi
    <i>Bilgisayar ve Öğretim Teknolojileri Eğitimi Bölümü</i> [Department]
        Bilgisayar ve Öğretim Teknolojileri Eğitimi Anabilim Dalı [ScienceDiscipline]
            <b>Bilgisayar ve Öğretim Teknolojileri Öğretmenliği Programı</b> [UndergraduateProgram]
</pre>