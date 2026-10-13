Чтобы получить красивое древовидное меню в Wiki на GitHub, вам нужно включить и заполнить пользовательскую боковую панель (Sidebar). [1, 2] 
Вот точный алгоритм, что и где нажимать на чистом проекте:

   1. Нажмите на вкладку Wiki в верхнем меню вашего репозитория. [1] 
   2. Создайте самую первую (главную) страницу, если еще не сделали этого (нажмите кнопку Create the first page, напишите любой текст и нажмите Save page). [1] 
   3. Справа от созданной страницы найдите блок Pages. В самом низу этого блока нажмите на кнопку + Add a custom sidebar (Добавить пользовательскую боковую панель). [1, 3] 
   4. Перед вами откроется текстовый редактор для страницы _Sidebar. Вставьте в него разметку Markdown, регулируя вложенность дерева с помощью пробелов (отступов): [2, 4] 

### **Мой проект*** **Тема 1**
  * [[Лист 1]]
  * [[Лист 2]]
  * **Подтема**
    * [[Лист 3]]
    * [[Лист 4]]
* **Тема 2**
  * [[Лист 5]]
  * [[Лист 6]]
  * **Подтема**
    * [[Лист 7]]
    * [[Лист 8]]


   1. Нажмите зеленую кнопку Save page (Сохранить страницу) внизу. [1, 3] 

## Важные нюансы разметки:

* 
* Чтобы получилась древовидная структура, каждая подтема или лист должны иметь дополнительные 2 или 4 пробела отступа перед звездочкой * относительно родительского элемента.
* Конструкция [[Имя страницы]] автоматически превращает текст в кликабельную ссылку на соответствующую страницу вашей Wiki. Названия страниц должны точно совпадать с теми, которые вы создадите. [2, 5] 
* 

Если вы хотите, чтобы дерево умело сворачиваться и разворачиваться по клику, дайте знать — я покажу, как обернуть эти списки в специальный HTML-тег details.

[1] [[https://docs.github.com](https://docs.github.com/ru/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)](https://docs.github.com/ru/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)
[2] [[https://nimblehq.co](https://nimblehq.co/compass/development/documentation/github-wiki/)](https://nimblehq.co/compass/development/documentation/github-wiki/)
[3] [[https://docs.github.com](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)
[4] [[https://www.oreilly.com](https://www.oreilly.com/library/view/github-essentials/9781789138337/5279e6fc-091e-4daf-bd09-d873175f828d.xhtml)](https://www.oreilly.com/library/view/github-essentials/9781789138337/5279e6fc-091e-4daf-bd09-d873175f828d.xhtml)
[5] [[https://blog.markdowntools.com](https://blog.markdowntools.com/posts/markdown-for-github-complete-workflow-guide)](https://blog.markdowntools.com/posts/markdown-for-github-complete-workflow-guide)

---

Чтобы списки сворачивались и разворачивались по клику, вам нужно использовать HTML-теги <details> и <summary>.
Отредактируйте вашу страницу _Sidebar и замените текст на следующий код:

### **Мой проект**

<details>
  <summary><b>Тема 1</b></summary>

  * [[Лист 1]]
  * [[Лист 2]]
  <details style="margin-left: 20px;">
    <summary><b>Подтема</b></summary>
    
    * [[Лист 3]]
    * [[Лист 4]]
  </details>
</details>

<details>
  <summary><b>Тема 2</b></summary>

  * [[Лист 5]]
  * [[Лист 6]]
  <details style="margin-left: 20px;">
    <summary><b>Подтема</b></summary>
    
    * [[Лист 7]]
    * [[Лист 8]]
  </details>
</details>

## 💡 Как это работает:

* <details> — создает сам скрытый блок.
* <summary> — это заголовок, на который пользователь будет нажимать для раскрытия списка.
* style="margin-left: 20px;" — сдвигает вложенную подтему вправо, чтобы визуально сохранить дерево.
* Если вы хотите, чтобы какая-то тема была открыта по умолчанию, добавьте атрибут open в тег: <details open>.

Нужно ли помочь с автоматической генерацией ссылок для страниц, или структура меню в боковой панели уже отображается корректно?


