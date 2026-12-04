---
term: INotifyPropertyChanged
fullName: Interface for notifying UI when a property value changes
category: C# Fundamentals
tags: [csharp, interface, databinding, mvvm, observer, event]
date: 2026-12-04
---

## In short
`INotifyPropertyChanged` is an interface that enables automatic UI updates when a property changes. Any class implementing it promises to raise a `PropertyChanged` event when a property value is modified. It's the bridge between data properties and UI frameworks in XAML-based applications.

## What it means for a C# developer
Implement this interface in your data models or ViewModels to automatically notify the UI when data changes:

```csharp
using System.ComponentModel;

public class User : INotifyPropertyChanged
{
    private string _name;
    private int _age;

    public string Name
    {
        get => _name;
        set
        {
            if (_name != value)
            {
                _name = value;
                OnPropertyChanged(nameof(Name));  // Notify UI
            }
        }
    }

    public int Age
    {
        get => _age;
        set
        {
            if (_age != value)
            {
                _age = value;
                OnPropertyChanged(nameof(Age));  // Notify UI
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}

// In XAML (WPF/MAUI):
// <TextBox Text="{Binding Name}" />  <!-- Automatically updates when Name changes -->
```

## The PropertyChanged event

Raise this event whenever a property value changes:

```csharp
public event PropertyChangedEventHandler PropertyChanged;

protected void OnPropertyChanged(string propertyName)
{
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

## CallerMemberName attribute (simplifies the pattern)

Instead of passing the property name as a string, let the compiler infer it:

```csharp
using System.Runtime.CompilerServices;

public class User : INotifyPropertyChanged
{
    private string _name;

    public string Name
    {
        get => _name;
        set
        {
            if (_name != value)
            {
                _name = value;
                OnPropertyChanged();  // No need to pass nameof(Name)
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

## ObservableCollection<T> for collections

For collections, use `ObservableCollection<T>` (which implements `INotifyCollectionChanged`):

```csharp
public class Tasks : INotifyPropertyChanged
{
    private ObservableCollection<Task> _items;

    public ObservableCollection<Task> Items
    {
        get => _items;
        set
        {
            if (_items != value)
            {
                _items = value;
                OnPropertyChanged(nameof(Items));
            }
        }
    }

    public Tasks()
    {
        Items = new ObservableCollection<Task>();
    }

    // ... OnPropertyChanged implementation ...
}

// In XAML:
// <ListBox ItemsSource="{Binding Items}" />  <!-- Automatically updates when items added/removed -->
```

## Frameworks using INotifyPropertyChanged

| Framework | Usage |
|-----------|-------|
| **WPF** | MVVM ViewModels inherit and implement `INotifyPropertyChanged` |
| **MAUI** | MVVM ViewModels inherit and implement `INotifyPropertyChanged` |
| **Blazor** | Less common (component state is managed differently) |
| **Entity Framework** | DbContext change tracking uses it |

## Example: MVVM ViewModel

```csharp
public class LoginViewModel : INotifyPropertyChanged
{
    private string _username;
    private string _password;
    private bool _isLoading;

    public string Username
    {
        get => _username;
        set
        {
            if (_username != value)
            {
                _username = value;
                OnPropertyChanged();
            }
        }
    }

    public string Password
    {
        get => _password;
        set
        {
            if (_password != value)
            {
                _password = value;
                OnPropertyChanged();
            }
        }
    }

    public bool IsLoading
    {
        get => _isLoading;
        set
        {
            if (_isLoading != value)
            {
                _isLoading = value;
                OnPropertyChanged();
            }
        }
    }

    public ICommand LoginCommand { get; }

    public LoginViewModel()
    {
        LoginCommand = new RelayCommand(Login);
    }

    private async void Login()
    {
        IsLoading = true;  // UI shows loading spinner automatically

        try
        {
            await AuthService.LoginAsync(Username, Password);
        }
        finally
        {
            IsLoading = false;  // UI hides spinner automatically
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

## Common mistakes

- **Forgetting to raise `PropertyChanged`**: UI won't update; looks like a bug.
- **Comparing by reference instead of value**: `if (_name != value)` check ensures we only raise the event when value actually changes.
- **Not using `CallerMemberName`**: Less boilerplate; cleaner code.
- **Property names as magic strings**: Use `nameof()` to avoid typos.

## Related terms
- [Data binding](/glossary/data-binding) (what it enables)
- [Observer pattern](/glossary/observer-pattern) (underlying pattern)
- [Event](/glossary/event) (how notifications work)
- [MVVM](/glossary/mvvm) (architecture that uses it)

## Learn more
- [Observer in .NET Applications](/content/notes/csharp-observer-in-dotnet-applications.md)
- [Events and Delegates in C#](/content/notes/csharp-events-and-delegates.md)
- Microsoft: [INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged)
- Microsoft: [CallerMemberName attribute](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.callermembernameattribute)
