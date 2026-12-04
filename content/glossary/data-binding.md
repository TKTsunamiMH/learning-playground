---
term: Data binding
fullName: Automatic synchronization between UI elements and data properties
category: UI & Frameworks
tags: [csharp, ui, databinding, mvvm, wpf, xaml, maui]
date: 2026-12-04
---

## In short
Data binding is a mechanism that automatically synchronizes data in a UI element (like a textbox or list) with a property in a data object. When the property changes, the UI updates automatically; when the user changes the UI, the property updates. It's powered by the Observer pattern.

## What it means for a C# developer
Instead of manually updating UI when data changes, declare a binding and let the framework handle it:

```csharp
// Without data binding: manual updates (error-prone)
public class UserService
{
    public User GetUser(int id) => new User { Name = "Alice", Age = 30 };
}

public partial class UserView
{
    private UserService _service;

    public void LoadUser(int userId)
    {
        var user = _service.GetUser(userId);
        nameTextBox.Text = user.Name;      // Manual update
        ageTextBox.Text = user.Age.ToString();  // Manual update
        
        // If Age changes, must manually update ageTextBox again
    }
}

// With data binding: automatic synchronization
public class UserViewModel : INotifyPropertyChanged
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
                OnPropertyChanged(nameof(Name));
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
                OnPropertyChanged(nameof(Age));
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}

// XAML (WPF/MAUI):
// <StackPanel DataContext="{Binding ViewModel}">
//     <TextBox Text="{Binding Name}" />    <!-- Automatically synced -->
//     <TextBox Text="{Binding Age}" />     <!-- Automatically synced -->
// </StackPanel>
```

## How data binding works

**Uni-directional binding** (property → UI):
```csharp
// XAML: One-way binding (default for most properties)
// <TextBlock Text="{Binding Name, Mode=OneWay}" />
// When Name changes, TextBlock updates

public class ViewModel : INotifyPropertyChanged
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
                OnPropertyChanged(nameof(Name));  // Triggers UI update
            }
        }
    }
}
```

**Bi-directional binding** (property ↔ UI):
```csharp
// XAML: Two-way binding
// <TextBox Text="{Binding Name, Mode=TwoWay}" />
// When Name changes, TextBox updates
// When user types in TextBox, Name updates

public class ViewModel : INotifyPropertyChanged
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
                OnPropertyChanged(nameof(Name));
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;
    // Framework calls PropertyChanged when Name is set via binding
}
```

## INotifyPropertyChanged (the observer interface)

The Observer pattern under the hood:

```csharp
public interface INotifyPropertyChanged
{
    event PropertyChangedEventHandler PropertyChanged;
}

// When a property changes, raise the event:
OnPropertyChanged(nameof(PropertyName));

// The UI framework subscribes and updates:
viewModel.PropertyChanged += (sender, e) =>
{
    if (e.PropertyName == nameof(PropertyName))
        UpdateUIElement();
};
```

## ObservableCollection<T> for lists

For collections, use `ObservableCollection<T>`:

```csharp
public class TaskViewModel : INotifyPropertyChanged
{
    private ObservableCollection<Task> _tasks;

    public ObservableCollection<Task> Tasks
    {
        get => _tasks;
        set
        {
            if (_tasks != value)
            {
                _tasks = value;
                OnPropertyChanged(nameof(Tasks));
            }
        }
    }

    public TaskViewModel()
    {
        Tasks = new ObservableCollection<Task>
        {
            new Task { Name = "Buy milk" },
            new Task { Name = "Write code" }
        };
    }
}

// XAML: List automatically updates when items are added/removed
// <ListBox ItemsSource="{Binding Tasks}" />
```

When you add/remove items, the UI list updates automatically.

## Frameworks that use data binding

| Framework | Binding Mechanism |
|-----------|---|
| **WPF** (Windows) | XAML bindings via `INotifyPropertyChanged`, `Binding` markup |
| **MAUI** (Cross-platform) | XAML bindings via `INotifyPropertyChanged`, `Binding` markup |
| **Blazor** (Web) | Component binding via `@bind`, `EventCallback<T>` |
| **Angular/React** (TypeScript/JS) | Similar concepts; different implementations |

## Common mistakes

- **Forgetting to call `OnPropertyChanged()`**: UI doesn't update because the event isn't raised.
- **Not implementing `INotifyPropertyChanged`**: Manual binding is error-prone.
- **Expensive operations in property setters**: Data binding calls setters frequently; keep them fast.
- **Binding to null or missing properties**: Runtime errors if the property doesn't exist on the data object.

## Related terms
- [Observer pattern](/glossary/observer-pattern) (underlying mechanism)
- [Event](/glossary/event) (how notifications happen)
- [MVVM](/glossary/mvvm) (architecture pattern that uses binding)
- [INotifyPropertyChanged](/glossary/inotifypropertychanged) (interface that enables binding)

## Learn more
- [Observer in .NET Applications](/content/notes/csharp-observer-in-dotnet-applications.md)
- [Events and Delegates in C#](/content/notes/csharp-events-and-delegates.md)
- Microsoft: [Data binding in WPF](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/data-binding-overview)
- Microsoft: [Data binding in MAUI](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/data-binding/)
