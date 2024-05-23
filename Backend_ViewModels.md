# ViewModels в ASP.NET core MVC
В ASP.NET MVC ViewModel (модель представления) представляет собой объект, который предназначен для передачи данных между контроллером и представлением. Он помогает изолировать логику бизнес-слоя от логики отображения, обеспечивая чистую и удобную передачу данных.

## Зачем нужны ViewModels?
1. Разделение логики:
ViewModels позволяют отделить логику бизнес-слоя (Models) от логики отображения (Views). Это упрощает поддержку и тестирование кода.

2. Упрощение данных:
ViewModels могут агрегировать данные из различных источников и предоставлять их представлению в удобной форме. Это особенно полезно, когда представление должно отображать информацию из нескольких моделей или таблиц базы данных.

3. Валидация данных:
ViewModels могут содержать атрибуты валидации, чтобы гарантировать, что данные, введенные пользователем, соответствуют определенным правилам до их обработки в контроллере.

# LoginViewModel
LoginViewModel — это модель представления (ViewModel), используемая для передачи данных между формой входа и контроллером, обеспечивая валидацию и структурирование ввода пользователя.

## Свойства
* Email: Поле для ввода email пользователя.
  * Атрибуты: [Required], [EmailAddress]
* Password: Поле для ввода пароля пользователя.
  * Атрибуты: [Required], [DataType(DataType.Password)]
* RememberMe: Поле чекбокса для опции "Запомнить меня".
  * Атрибут: [Display(Name = "Помнишь пароль?")]

```c#
public class LoginViewModel
{
	[Required]
	[EmailAddress]
	public string Email { get; set; }

	[Required]
	[DataType(DataType.Password)]
	public string Password { get; set; }

	[Display(Name = "Помнишь пароль?")]
	public bool RememberMe { get; set; }
}
```

# ManageUserRolesViewModel
ManageUserRolesViewModel — это модель представления (ViewModel), используемая для передачи данных между формой управления ролями пользователя и контроллером. Она помогает структурировать информацию о ролях пользователя и их выборе.

## Свойства
* RoleName: Имя роли.
* Selected: Флаг, указывающий, выбрана ли роль для пользователя.
* UserId: Идентификатор пользователя.
```c#
public class ManageUserRolesViewModel
{
    public string RoleName { get; set; }
    public bool Selected { get; set; }
    public string UserId { get; set; }
}
```

# RegisterViewModel
RegisterViewModel — это модель представления (ViewModel), используемая для передачи данных между формой регистрации и контроллером. Она обеспечивает валидацию данных и структурирует ввод пользователя.

## Свойства
* Email: Поле для ввода email пользователя.
  * Атрибуты: [Required], [EmailAddress]
* Password: Поле для ввода пароля пользователя.
  * Атрибуты: [Required], [DataType(DataType.Password)]
* ConfirmPassword: Поле для повторного ввода пароля пользователя, используемое для подтверждения.
  * Атрибуты: [DataType(DataType.Password)], [Display(Name = "Повторите пароль")], [Compare("Password", ErrorMessage = "Пароли не совпадают")]
```c#
public class RegisterViewModel
{
	[Required]
	[EmailAddress]
	public string Email { get; set; }

	[Required]
	[DataType(DataType.Password)]
	public string Password { get; set; }

	[DataType(DataType.Password)]
	[Display(Name = "Повторите пароль")]
	[Compare("Password", ErrorMessage = "Пароли не совпадают")]
	public string ConfirmPassword { get; set; }
}
```

# UserRolesViewModel
UserRolesViewModel — это модель представления (ViewModel), используемая для передачи данных о пользователях и их ролях между контроллером и представлением. Она предоставляет удобный способ структурировать информацию о пользователях и их текущих ролях.

## Свойства
UserId: Идентификатор пользователя.
Email: Email пользователя.
Roles: Коллекция ролей, которыми обладает пользователь.
```c#
public class UserRolesViewModel
{
    public string UserId { get; set; }
    public string Email { get; set; }
    public IEnumerable<string> Roles { get; set; }
}
```
