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

# Navigating Between Units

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
ONDOKUZ MAYIS ÜNİVERSİTESİ (University)
    19 MAYIS SAMSUN DEVLET KONSERVATUVARI (Academy)
        MÜZİK BÖLÜMÜ (Department)
            GELENEKSEL TÜRK MÜZİKLERİ ANABİLİM DALI (ScienceDiscipline)
            KOMPOZİSYON VE ORKESTRA ŞEFLİĞİ ANASANAT DALI (ArtDiscipline)
            ÜFLEMELİ VE VURMALI ÇALGILAR ANASANAT DALI (ArtDiscipline)
        MÜZİKOLOJİ BÖLÜMÜ (Department)
            GELENEKSEL VE MODAL MÜZİK ANASANAT DALI (ArtDiscipline)
            GENEL MÜZİKOLOJİ ANASANAT DALI (ArtDiscipline)
        SAHNE SANATLARI BÖLÜMÜ (Department)
            BALE ANASANAT DALI (ArtDiscipline)
            OPERA ANASANAT DALI (ArtDiscipline)
```

You can navigate your way between departments with `parent`, `root`, `ancestors`, `children`, `siblings`, `subtree` and `descendants` methods.

### parent

Let's take a look to **OPERA ANASANAT DALI (ArtDiscipline)**. `parent` will return you the parent unit:

```ruby
> ArtDiscipline.find(56).parent
```

will return you this:

```
ONDOKUZ MAYIS ÜNİVERSİTESİ (University)
    19 MAYIS SAMSUN DEVLET KONSERVATUVARI (Academy)
        MÜZİK BÖLÜMÜ (Department)
            GELENEKSEL TÜRK MÜZİKLERİ ANABİLİM DALI (ScienceDiscipline)
            KOMPOZİSYON VE ORKESTRA ŞEFLİĞİ ANASANAT DALI (ArtDiscipline)
            ÜFLEMELİ VE VURMALI ÇALGILAR ANASANAT DALI (ArtDiscipline)
        MÜZİKOLOJİ BÖLÜMÜ (Department)
            GELENEKSEL VE MODAL MÜZİK ANASANAT DALI (ArtDiscipline)
            GENEL MÜZİKOLOJİ ANASANAT DALI (ArtDiscipline)
        **SAHNE SANATLARI BÖLÜMÜ (Department)**
            BALE ANASANAT DALI (ArtDiscipline)
            OPERA ANASANAT DALI (ArtDiscipline)
```