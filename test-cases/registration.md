...
- summary: 
   Форма регистрации c валидными данными
  requirement: 
    На странице заполнено каждое поле
  prerequisites: 
   Открыта форма регистрации
  test-data: |
    -
  steps:
    - Выбрать пол - мужчина
    - Ввести в поле имя - Ivan
    - Ввести в поле фамилию - Ivanov
    - Ввести в поле email - ivanivanov58@gmail.com
    - Ввести в поле пароль - Password!2
    - Ввести  в поле повтор пароля - Password!2
    - Нажать кнопку - Регистрация
  expected-result: 
      Появляется сообщение об успешной регистрации - Your registration completed

- summary: 
   Форма регистрации с пустым полем - имя
  requirement: 
    На странице заполнено каждое поле, кроме - имя
  prerequisites: 
   Открыта форма регистрации
  test-data: |
    -
  steps:
    - Выбрать пол - мужчина
    - Оставить  поле имя пустым 
    - Ввести в поле фамилию - Ivanov
    - Ввести в поле email - ivanivanov58@gmail.com
    - Ввести в поле пароль - Password!2
    - Ввести  в поле повтор пароля - Password!2
    - Нажать кнопку - Регистрация
  expected-result: 
      Появляется сообщение рядом с пустой формой - это поле обязательно

- summary: 
   Форма регистрации где поле - фамилия содержит 30 символов
  requirement: 
    На странице заполнено каждое поле
  prerequisites: 
   Открыта форма регистрации
  test-data: |
    -
  steps:
    - Выбрать пол - мужчина
    - Ввести в поле имя - Ivan
    - Ввести в поле фамилию - Ivanovivanovivanovivanovivanov
    - Ввести в поле email - ivanivanov58@gmail.com
    - Ввести в поле пароль - Password!2
    - Ввести  в поле повтор пароля - Password!2
    - Нажать кнопку - Регистрация
  expected-result: 
      Появляется сообщение об ошибке - We're sorry, an internal error occurred.Our supporting staff has been notified of this error and will address the issue shortly.We apologize for the inconvenience.Please try clicking your browsers 'back' button or try reloading the home page.If you continue to receive this message, please try again in a little while.Thank you for your patience

 - summary: 
   Форма регистрации где поле - email не валидно
  requirement: 
    На странице заполнено каждое поле
  prerequisites: 
   Открыта форма регистрации
  test-data: |
    -
  steps:
    - Выбрать пол - мужчина
    - Ввести в поле имя - Ivan
    - Ввести в поле фамилию - Ivanov
    - Ввести в поле email - ivanivanov58gmail.com
    - Ввести в поле пароль - Password!2
    - Ввести  в поле повтор пароля - Password!2
    - Нажать кнопку - Регистрация
  expected-result:
      Появляется сообщение рядом с пустой формой - неправильный email

- summary: 
   Форма регистрации где поле - пароль содержит 5 символов
  requirement: 
    На странице заполнено каждое поле
  prerequisites: 
   Открыта форма регистрации
  test-data: |
    -
  steps:
    - Выбрать пол - мужчина
    - Ввести в поле имя - Ivan
    - Ввести в поле фамилию - Ivanov
    - Ввести в поле email - ivanivanov58@gmail.com
    - Ввести в поле пароль - Passw
    - Ввести  в поле повтор пароля - Passw
    - Нажать кнопку - Регистрация
  expected-result:
      Появляется сообщение о том, что пароль должен содержать не менее 6 символов

- summary: 
   Форма регистрации где поле -  подтверждение пароль не идентичен полю - пароль 
  requirement: 
    На странице заполнено каждое поле
  prerequisites: 
   Открыта форма регистрации
  test-data: |
    -
  steps:
    - Выбрать пол - мужчина
    - Ввести в поле имя - Ivan
    - Ввести в поле фамилию - Ivanov
    - Ввести в поле email - ivanivanov58@gmail.com
    - Ввести в поле пароль - Passworrd
    - Ввести  в поле повтор пароля - Passw
    - Нажать кнопку - Регистрация
  expected-result:
      Появляется сообщение о том, что пароль должен совпадать
      
      
