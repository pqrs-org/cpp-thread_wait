[![Build Status](https://github.com/pqrs-org/cpp-thread_wait/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-thread_wait/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-thread_wait/blob/main/LICENSE.md)

# cpp-thread_wait

A small one-shot thread notification helper.

You can wait another thread by using the following methods.

- `pqrs::thread_wait::wait_notice`
- `pqrs::thread_wait::wait_notice_for`
- `pqrs::thread_wait::notify`

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Usage

```cpp
#include <chrono>
#include <iostream>
#include <pqrs/thread_wait.hpp>
#include <thread>

int main() {
  int i = 0;

  // Create `pqrs::thread_wait`.
  auto w = pqrs::make_thread_wait();

  // Note: You must capture `pqrs::thread_wait` by copy.
  // (Do not capture by reference like [&w].)
  auto thread = std::thread([&i, w] {
    std::this_thread::sleep_for(std::chrono::milliseconds(500));
    i = 100;

    w->notify();
  });

  std::cout << i << std::endl; // 0

  // Wait until another thread calls `pqrs::thread_wait::notify`.
  w->wait_notice();

  std::cout << i << std::endl; // 100

  // You can also wait with a timeout.
  auto w2 = pqrs::make_thread_wait();
  auto notified = w2->wait_notice_for(std::chrono::seconds(1));
  std::cout << "notified: " << std::boolalpha << notified << std::endl; // false

  thread.join();

  return 0;
}
```

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
