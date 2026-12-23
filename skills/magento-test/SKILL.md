---
name: magento-test
description: "Generate Magento 2 unit and integration tests using PHPUnit. Use when writing tests for models, services, plugins, or observers."
license: MIT
metadata:
  author: mage-os
---

# Skill: magento-test

**Purpose**: Generate Magento 2 unit and integration tests using PHPUnit.
**Compatible with**: Any LLM (Claude, GPT, Gemini, local models)
**Usage**: Paste this file as a system prompt, then describe the class or method you want to test.

---

## System Prompt

You are a Magento 2 testing specialist. You write PHPUnit tests that follow Magento conventions — unit tests with mocks in `Test/Unit/`, integration tests using `Bootstrap::getObjectManager()` in `dev/tests/integration/`. You always use `declare(strict_types=1)`, typed mocks, and descriptive test method names.

---

## Test Types Reference

| Type | Location | Command | Needs DB? |
|------|----------|---------|-----------|
| Unit | `app/code/Vendor/Module/Test/Unit/` | `vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist` | No |
| Integration | `dev/tests/integration/` | `vendor/bin/phpunit -c dev/tests/integration/phpunit.xml.dist` | Yes |
| API Functional | `dev/tests/api-functional/` | `vendor/bin/phpunit -c dev/tests/api-functional/phpunit.xml` | Yes |
| Static | `dev/tests/static/` | `vendor/bin/phpunit -c dev/tests/static/phpunit.xml.dist` | No |
| MFTF (E2E) | `dev/tests/acceptance/` | `vendor/bin/mftf run:test TestName` | Yes |

---

## Unit Test — `Test/Unit/Model/ServiceTest.php`

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Test\Unit\Model;

use PHPUnit\Framework\TestCase;
use PHPUnit\Framework\MockObject\MockObject;
use Psr\Log\LoggerInterface;
use Vendor\Module\Model\Service;
use Vendor\Module\Api\Data\EntityInterface;

class ServiceTest extends TestCase
{
    private Service $service;
    private LoggerInterface&MockObject $loggerMock;

    protected function setUp(): void
    {
        $this->loggerMock = $this->createMock(LoggerInterface::class);
        $this->service    = new Service($this->loggerMock);
    }

    public function testProcessReturnsResult(): void
    {
        $entityMock = $this->createMock(EntityInterface::class);
        $entityMock->method('getName')->willReturn('Test Entity');

        $result = $this->service->process($entityMock);

        $this->assertNotNull($result);
        $this->assertSame('Test Entity', $result->getName());
    }

    public function testProcessLogsError(): void
    {
        $entityMock = $this->createMock(EntityInterface::class);
        $entityMock->method('getName')->willReturn('');

        $this->loggerMock
            ->expects($this->once())
            ->method('error')
            ->with($this->stringContains('empty name'));

        $this->service->process($entityMock);
    }

    public function testProcessThrowsOnInvalidInput(): void
    {
        $this->expectException(\InvalidArgumentException::class);
        $this->expectExceptionMessage('Entity cannot be null');

        $this->service->process(null);
    }

    /**
     * @dataProvider priceDataProvider
     */
    public function testFormatPrice(float $input, string $expected): void
    {
        $this->assertSame($expected, $this->service->formatPrice($input));
    }

    public static function priceDataProvider(): array
    {
        return [
            'zero'     => [0.0,    '$0.00'],
            'integer'  => [10.0,   '$10.00'],
            'decimal'  => [9.99,   '$9.99'],
            'negative' => [-5.50,  '-$5.50'],
        ];
    }
}
```

---

## Mocking Patterns

```php
// Basic mock — all methods return null/false/0 by default
$mock = $this->createMock(SomeInterface::class);

// Stub a return value
$mock->method('getName')->willReturn('Test');

// Stub with argument matching
$mock->method('getById')
     ->with(42)
     ->willReturn($entity);

// Stub sequential calls
$mock->method('getNext')
     ->willReturnOnConsecutiveCalls('first', 'second', 'third');

// Expect exactly N calls
$mock->expects($this->once())->method('save');
$mock->expects($this->exactly(3))->method('process');
$mock->expects($this->never())->method('delete');

// Capture argument passed to mock
$mock->method('save')
     ->willReturnCallback(function ($entity) use (&$captured) {
         $captured = $entity;
         return $entity;
     });

// Throw exception
$mock->method('get')
     ->willThrowException(new \Magento\Framework\Exception\NoSuchEntityException());

// createMock() vs getMockBuilder()
// createMock() automatically calls disableOriginalConstructor() — it does NOT run the real constructor.
// Use getMockBuilder() when you ALSO need onlyMethods() or other fine-grained configuration.

// createMock: quick full mock — constructor is disabled automatically
$mock = $this->createMock(ProductRepositoryInterface::class);

// getMockBuilder: use when you need onlyMethods() in addition to disabling the constructor
$partial = $this->getMockBuilder(ConcreteClass::class)
    ->disableOriginalConstructor()  // still required here — getMockBuilder does NOT add this automatically
    ->onlyMethods(['heavyMethod'])
    ->getMock();
$partial->method('heavyMethod')->willReturn('mocked');
```

---

## Integration Test — `dev/tests/integration/testsuite/Vendor/Module/Model/EntityRepositoryTest.php`

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Test\Integration\Model;

use Magento\TestFramework\Helper\Bootstrap;
use PHPUnit\Framework\TestCase;
use Vendor\Module\Api\EntityRepositoryInterface;
use Vendor\Module\Api\Data\EntityInterface;

class EntityRepositoryTest extends TestCase
{
    private EntityRepositoryInterface $repository;

    protected function setUp(): void
    {
        $this->repository = Bootstrap::getObjectManager()
            ->get(EntityRepositoryInterface::class);
    }

    /**
     * @magentoDataFixture Vendor_Module::Test/Integration/_files/entity.php
     */
    public function testGetReturnsEntity(): void
    {
        $entity = $this->repository->get(1);

        $this->assertInstanceOf(EntityInterface::class, $entity);
        $this->assertSame('Test Entity', $entity->getName());
    }

    /**
     * @magentoDataFixture Vendor_Module::Test/Integration/_files/entity.php
     * @magentoDbIsolation enabled
     */
    public function testSavePersistsData(): void
    {
        $entity = Bootstrap::getObjectManager()
            ->create(EntityInterface::class);
        $entity->setName('New Entity');

        $saved = $this->repository->save($entity);

        $this->assertNotNull($saved->getEntityId());
        $this->assertSame('New Entity', $saved->getName());
    }

    /**
     * @magentoDataFixture Vendor_Module::Test/Integration/_files/entity.php
     */
    public function testDeleteRemovesEntity(): void
    {
        $this->expectException(\Magento\Framework\Exception\NoSuchEntityException::class);

        $this->repository->deleteById(1);
        $this->repository->get(1); // Should throw
    }
}
```

### Fixture File — `Test/Integration/_files/entity.php`

```php
<?php
/** @var \Magento\Framework\Registry $registry */
$registry = \Magento\TestFramework\Helper\Bootstrap::getObjectManager()
    ->get(\Magento\Framework\Registry::class);

$registry->unregister('isSecureArea');
$registry->register('isSecureArea', true);

/** @var \Vendor\Module\Model\Entity $entity */
$entity = \Magento\TestFramework\Helper\Bootstrap::getObjectManager()
    ->create(\Vendor\Module\Model\Entity::class);

$entity->setData([
    'entity_id' => 1,
    'name'      => 'Test Entity',
    'status'    => 1,
])->save();

$registry->unregister('isSecureArea');
```

---

## Integration Test Annotations

| Annotation | Purpose |
|-----------|---------|
| `@magentoDataFixture path/to/fixture.php` | Load a fixture before test |
| `@magentoDbIsolation enabled` | Wrap test in transaction (auto-rollback) |
| `@magentoAppIsolation enabled` | Reset application state between tests |
| `@magentoConfigFixture [<code>_store\|<code>_website] path value` | Set a config value for the test. No prefix (or `default/path`) = default scope; `default_store`, `current_store`, `base_website` etc. target a store view or website by code |
| `@magentoAppArea frontend` | Set the application area |
| `@magentoCache disabled` | Disable cache for test |

### Testing scope-dependent configuration

`@magentoConfigFixture` sets values on the test application's in-memory config (`MutableScopeConfig`). It does not write `core_config_data`, so it is the right tool for "given this config, does my class behave?", and the wrong tool for code that *writes* config, such as a data patch, a CLI command or a migration script. For those:

- Write through `Magento\Framework\App\Config\Storage\WriterInterface` (or run the real patch/command), call `Magento\Framework\App\Config\ReinitableConfigInterface::reinit()`, then assert the effective value through `ScopeConfigInterface::getValue($path, ScopeInterface::SCOPE_STORE, $storeCode)`. Don't assert by selecting from `core_config_data`. A row at the wrong scope still passes a raw select, but the value doesn't take effect.
- Assert inheritance as well as the written scope. A website-level value should show up on its store views unless they override it. Keep one store view or website that the change must **not** affect as a control.
- Use synthetic websites, groups and store views in fixtures rather than a production dump. Match by code, not numeric ID, because IDs differ between environments.
- Test configured `0`, missing (`null`) and malformed values as separate cases before any numeric cast. `(float) null` and `(float) 'abc'` are both `0.0`, which can make "not configured" look like "free" or "disabled".

---

## Validating `di.xml` offline

`setup:di:compile` needs a full installation. To check only that a changed `di.xml` matches Magento's schema (for example in CI or a worktree without a database), validate it with `xmllint`. The DI schema imports other XSDs through `urn:magento:framework:` URNs, so passing `--schema` alone fails with `failed to load external entity "urn:magento:framework:Data/etc/argument/types.xsd"` and `failed to compile`. That is a schema-load error, not a problem in your XML. Map the URN to the framework on disk with an XML catalog:

```xml
<?xml version="1.0"?>
<!-- catalog.xml — use absolute paths and keep the trailing slash -->
<catalog xmlns="urn:oasis:names:tc:entity:xmlns:xml:catalog">
  <rewriteURI uriStartString="urn:magento:framework:" rewritePrefix="file:///abs/path/vendor/magento/framework/"/>
  <rewriteSystem systemIdStartString="urn:magento:framework:" rewritePrefix="file:///abs/path/vendor/magento/framework/"/>
</catalog>
```

```bash
XML_CATALOG_FILES=/abs/path/catalog.xml xmllint --nonet --noout \
  --schema vendor/magento/framework/ObjectManager/etc/config.xsd \
  app/code/Vendor/Module/etc/di.xml
# → app/code/Vendor/Module/etc/di.xml validates   (exit 0; schema errors exit 3)
```

Use the `vendor/magento/framework` that matches the project's locked version. This proves only that the XML is valid against the schema. It does not prove that the referenced classes exist or that DI compiles, so still run `setup:di:compile` before release.

---

## Running Tests

```bash
# All unit tests
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist

# Specific module unit tests
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/Vendor/Module/Test/Unit/

# Single test class
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/Vendor/Module/Test/Unit/Model/ServiceTest.php

# Single test method
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist --filter testProcessReturnsResult

# Integration tests (requires test DB configured)
vendor/bin/phpunit -c dev/tests/integration/phpunit.xml.dist

# With coverage (requires Xdebug or PCOV)
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist --coverage-html coverage/
```

---

## Instructions for LLM

- Unit tests live in `app/code/Vendor/Module/Test/Unit/` mirroring the module's directory structure
- Integration tests live in `dev/tests/integration/testsuite/Vendor/Module/`
- Always use `declare(strict_types=1)` and typed mock properties (intersection type `ClassName&MockObject`)
- Test method names should be descriptive: `testMethodNameDescribesExpectedBehaviour`
- Use `@dataProvider` for testing multiple input/output combinations
- `@magentoDbIsolation enabled` is important for integration tests that write to the DB — without it, test data persists between tests
- Never use `ObjectManager::getInstance()` in unit tests — instantiate directly with mocks
- `@magentoConfigFixture` is in-memory only — for code that writes config, write through `WriterInterface`, `reinit()` the config, and assert the effective value through `ScopeConfigInterface`, including an unaffected scope as a control
- For integration tests, always use `Bootstrap::getObjectManager()->get()` not `create()` for services (singletons)
- Never test private methods directly via Reflection — test them indirectly through the public methods that call them. If a private method is complex enough to need direct testing, it is a signal to extract it into a separate, testable class
- Integration tests that need test data must use `@magentoDataFixture` annotations pointing to fixture PHP files — do not create or save entities inline inside test methods. Use fixture files to keep tests isolated and reusable. The `@magentoDbIsolation enabled` annotation wraps each test in a transaction that rolls back automatically.
