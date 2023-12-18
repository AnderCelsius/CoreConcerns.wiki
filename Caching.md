# CoreConcerns Wiki

Welcome to the CoreConcerns Wiki! This page provides a comprehensive guide to using the CoreConcerns library with a focus on the InMemoryCache implementation.

## Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Using InMemoryCache](#using-inmemorycache)
  - [Getting Started](#getting-started)
  - [Advanced Configuration](#advanced-configuration)
  - [Best Practices](#best-practices)
- [Roadmap for Caching](#roadmap-for-caching)
- [Contributing](#contributing)
- [License](#license)

## Introduction

CoreConcerns is designed to handle cross-cutting concerns for .NET applications in a standardized way. It simplifies integration and usage of common functionalities like caching, logging, and validation. The library is currently equipped with an `InMemoryCache` provider, and future developments will include additional providers for distributed caching solutions.

## Installation

To install CoreConcerns, use the following NuGet command:

```shell
dotnet add package CoreConcerns
```

Or, search for `CoreConcerns` in the NuGet Package Manager UI and install it from there.

## Using InMemoryCache

### Getting Started

To use the `InMemoryCache` provider, first register it with the dependency injection container in your `Startup.cs` or `Program.cs`:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddInMemoryCacheProvider();
}
```

Then, inject the `ICacheProvider` interface into your services or controllers where you need caching:

```csharp
public class MyService
{
    private readonly ICacheProvider _cacheProvider;

    public MyService(ICacheProvider cacheProvider)
    {
        _cacheProvider = cacheProvider;
    }

    public async Task CacheDataAsync(string key, object data)
    {
        await _cacheProvider.SetAsync(key, data, TimeSpan.FromMinutes(30));
    }

    public async Task<object> FetchCachedDataAsync(string key)
    {
        return await _cacheProvider.GetAsync<object>(key);
    }
}
```

### Advanced Configuration

The `InMemoryCache` provider supports setting both absolute and sliding expiration times for cached items. Here's how you can specify these settings:

```csharp
// Set an item with a 1-hour absolute expiration
await _cacheProvider.SetAsync("absKey", data, absoluteExpireTime: TimeSpan.FromHours(1));

// Set an item with a 15-minute sliding expiration
await _cacheProvider.SetAsync("slideKey", data, unusedExpireTime: TimeSpan.FromMinutes(15));
```

### Best Practices

- **Cache Key Design**: Use meaningful and unique cache keys to avoid collisions.
- **Memory Management**: Be mindful of the memory footprint of cached items, especially in high-throughput scenarios.
- **Consistency**: Ensure cache consistency with the primary data source, particularly when data changes.

## Roadmap for Caching

While the `InMemoryCache` provides robust caching for many scenarios, future development will focus on extending caching capabilities to support distributed caching mechanisms. This will enable applications to scale out and maintain cache state across multiple servers and restarts.

Planned enhancements include:

- **Distributed Cache Providers**: Integration with Redis, Memcached, and other distributed caching platforms.
- **Cache Invalidation Strategies**: Mechanisms to invalidate cache entries based on dependencies or data changes.

## Contributing

We welcome contributions to the CoreConcerns project. If you have ideas for improvement or have identified issues, please follow our contribution guidelines detailed in the repository's CONTRIBUTING.md file.

## License

CoreConcerns is released under the [MIT License](https://opensource.org/licenses/MIT). This license permits free usage in personal and commercial applications, with requirements for attribution and an allowance for the creation of derivative works.