**Name:** "JavaScript XXL: Architecture, Tips & Tricks on large projects"

**Landing page:** [https://events.epam.com/events/javascript-xxl](https://events.epam.com/events/javascript-xxl)

**Stream:** [https://www.youtube.com/watch?v=0hvNrcx3EEc](https://www.youtube.com/watch?v=0hvNrcx3EEc)


Books recommended:

1. "Architecture of Open Source systems" 2 volumes

1. Carnegie Mellon University: “Software Architecture practices”

1. Carnegie Mellon University: “Documenting Software architecture"


Гильдии — группы сотрудников разных команд одного проекта. Обсуждают принятые решения, анализируют влияние тех или иных изменений на разные части проекта. Делятся знаниями. 


Two levels of code review: 

1. local review stage is tended to check workability of changes. 

1. cross team review tends to check code compatibility with different teams’ code.

To be merged to master diff should have at least 2 points during reviews. 


Epam's DHL project uses Gerit, ESLint.

CI: Jenkins. Does not recommend to use it in favor of something like TeamCity. 


# Quotations:

* "Ну ёб вашу мать!" (с) докладчик