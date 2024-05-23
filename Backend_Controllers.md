# Контроллеры в ASP.NET MVC
Контроллеры являются неотъемлемой частью паттерна MVC (Model-View-Controller) в ASP.NET. Они отвечают за обработку входящих запросов, взаимодействие с моделью и возврат соответствующего представления. Контроллеры определяют логику обработки запросов и управляют потоками данных между моделью и представлением.

## Основные аспекты контроллеров
### 1. Создание контроллера:
Контроллеры в ASP.NET MVC обычно располагаются в папке Controllers и наследуются от класса Controller. Например:
```c#
public class HomeController : Controller
{
    public IActionResult Index()
    {
        return View();
    }
}
```
### 2. Действия (Actions):
Каждый метод в контроллере, возвращающий IActionResult (или ActionResult), является действием. Действия обрабатывают входящие HTTP-запросы и определяют, какое представление или результат должен быть возвращен.

### 3. Типы возвращаемых значений:
Контроллеры могут возвращать различные типы результатов, такие как:

* ViewResult (представление)
* JsonResult (данные в формате JSON)
* RedirectResult (перенаправление)
* ContentResult (простое текстовое содержимое)

### 4. Фильтры:
Фильтры позволяют выполнять код до или после выполнения действия. Они полезны для аутентификации, авторизации, логирования и других задач. Примеры фильтров включают Authorize, ActionFilter, ExceptionFilter и другие.
```c#
[Authorize]
public class AdminController : Controller
{
    public IActionResult Login()
    {
        return View();
    }
}
```

# AccountController
Контроллер AccountController отвечает за управление действиями, связанными с учетными записями пользователей, такими как регистрация, вход в систему и выход из системы. Он взаимодействует с UserManager и SignInManager для выполнения операций с пользователями.

## Конструктор

```c#
public AccountController(UserManager<ApplicationUser> userManager, SignInManager<ApplicationUser> signInManager)
{
    _userManager = userManager;
    _signInManager = signInManager;
}
```
Конструктор принимает UserManager и SignInManager через внедрение зависимостей (Dependency Injection), что позволяет управлять пользователями и их аутентификацией.

## Действия контроллера
Регистрация
* GET Register - возвращает представление формы регистрации.
```c#
[HttpGet]
public IActionResult Register() => View();
```

* POST Register - Обрабатывает данные, введенные пользователем в форму регистрации, создает нового пользователя и выполняет вход.
```c#
[HttpPost]
public async Task<IActionResult> Register(RegisterViewModel model)
{
    if (ModelState.IsValid)
    {
        var user = new ApplicationUser { UserName = model.Email, Email = model.Email };
        var result = await _userManager.CreateAsync(user, model.Password);
        if (result.Succeeded)
        {
            await _signInManager.SignInAsync(user, isPersistent: false);
            return RedirectToAction("Films", "Home");
        }

        foreach (var error in result.Errors)
        {
            ModelState.AddModelError(string.Empty, error.Description);
        }
    }
    return View(model);
}
```

Вход в систему
* GET Login - Возвращает представление формы входа.
```c#
[HttpGet]
public IActionResult Login() => View();
```

* POST Login - Обрабатывает данные, введенные пользователем в форму входа, и выполняет аутентификацию.
```c#
[HttpPost]
public async Task<IActionResult> Login(LoginViewModel model)
{
    if (ModelState.IsValid)
    {
        var result = await _signInManager.PasswordSignInAsync(model.Email, model.Password, model.RememberMe, lockoutOnFailure: false);
        if (result.Succeeded)
        {
            return RedirectToAction("Films", "Home");
        }
        ModelState.AddModelError(string.Empty, "Invalid login attempt.");
    }

    return View(model);
}
```

Выход из системы
* POST Logout - Выполняет выход пользователя из системы.
```c#
[HttpPost]
public async Task<IActionResult> Logout()
{
    await _signInManager.SignOutAsync();
    return RedirectToAction("Films", "Home");
}
```

# HomeController
Контроллер HomeController отвечает за обработку запросов, связанных с домашней страницей и отображением списка фильмов. Он взаимодействует с репозиторием фильмов IFilmRepository для получения данных о фильмах.

## Конструктор
```c#
public HomeController(IFilmRepository repository)
{
    this.repository = repository;
}
```
Конструктор принимает объект IFilmRepository через внедрение зависимостей (Dependency Injection), что позволяет контроллеру получать доступ к данным фильмов.

## Действия контроллера
Главная страница
* Index - Возвращает представление главной страницы.
```c#
public IActionResult Index()
{
    return View();
}
```

Список фильмов
* Films - Возвращает представление со списком всех фильмов, включая их рейтинги.
```c#
public IActionResult Films()
{
    return View(repository.Films.Include(f => f.Ratings).ToList());
}
```

# RolesController
Контроллер RolesController отвечает за управление ролями пользователей в приложении. Он позволяет просматривать существующие роли и создавать новые. Контроллер защищен атрибутом [Authorize(Roles = "Admin")], что ограничивает доступ к действиям только пользователями с ролью "Admin".

## Конструктор
```c#
public RolesController(RoleManager<IdentityRole> roleManager)
{
    _roleManager = roleManager;
}
```
Конструктор принимает RoleManager<IdentityRole> через внедрение зависимостей (Dependency Injection), что позволяет контроллеру управлять ролями.

## Действия контроллера
Просмотр ролей
* Roles - Возвращает представление со списком всех ролей.
```c#
public IActionResult Roles()
{
    var roles = _roleManager.Roles;
    return View(roles);
}
```

Создание новой роли
* GET Create - Возвращает представление формы для создания новой роли.
```c#
public IActionResult Create() => View();
```

* POST Create - Обрабатывает данные, введенные пользователем в форму создания новой роли, и создает новую роль.
```c#
[HttpPost]
public async Task<IActionResult> Create(string roleName)
{
    if (!string.IsNullOrEmpty(roleName))
    {
        var result = await _roleManager.CreateAsync(new IdentityRole(roleName));
        if (result.Succeeded)
        {
            return RedirectToAction("Roles");
        }
        foreach (var error in result.Errors)
        {
            ModelState.AddModelError("", error.Description);
        }
    }
    return View();
}
```

# UserRolesController
Контроллер UserRolesController отвечает за управление ролями пользователей в приложении. Он позволяет просматривать пользователей с их ролями и управлять ролями отдельных пользователей.

## Конструктор
```c#
public UserRolesController(UserManager<ApplicationUser> userManager, RoleManager<IdentityRole> roleManager)
{
    _userManager = userManager;
    _roleManager = roleManager;
}
```

Конструктор принимает UserManager<ApplicationUser> и RoleManager<IdentityRole> через внедрение зависимостей, что позволяет контроллеру управлять пользователями и ролями.

## Действия контроллера
Просмотр пользователей и их ролей
* Index - Асинхронное действие, которое возвращает представление со списком пользователей и их ролей. Для каждого пользователя создается UserRolesViewModel, 
включающий идентификатор пользователя, его email и список ролей.

Получение ролей пользователя
* GetUserRoles - Приватный метод, который асинхронно получает список ролей для конкретного пользователя.

Управление ролями пользователя
* GET Manage - Асинхронное действие, которое возвращает представление для управления ролями конкретного пользователя. Для каждого пользователя и роли создается ManageUserRolesViewModel, включающий имя роли, идентификатор пользователя и флаг, указывающий, назначена ли роль пользователю.

* POST Manage - Асинхронное действие, которое обрабатывает данные формы управления ролями. Оно удаляет все текущие роли пользователя и назначает ему выбранные роли.