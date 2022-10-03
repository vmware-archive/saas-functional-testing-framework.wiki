## Configuring and starting an executable JAR locally

The simplest way to configure and start a local process for your test is to define a LocalTestProcessCtl bean in your test's configuration.
```
@Bean
public LocalTestProcessCtl appUnderTestPrcess() {
    return LocalTestProcessCtl.builder()
        .command(() -> new CommandLine("java").addArgument("-jar").addArgument("my-app.jar"))
        .build();
}
```

- ### Waiting for your process to start

You can define a WaitStrategy so test execution starts after your process is fully online.
```
@Bean
public LocalTestProcessCtl appUnderTestPrcess() {
    return LocalTestProcessCtl.builder()
        .command(() -> "java -jar my-app.jar")
        .waitingFor(new WaitStrategyBuilder().forLogMessagePattern("All systems up").build())
        .build();
}
```
The above configuration will run your process and scan its output looking for the specified message pattern. Test execution will start only after the given log message is read.

- ### Using the LocalAppProcessConfigTemplate 
  

Instead of manually building your test process, you can externalize this configuration. The below example shows how to do that. To learn more about externalized spring configuration, you can read [this article](https://docs.spring.io/spring-boot/docs/2.1.9.RELEASE/reference/html/boot-features-external-config.html).
```
@Configuration
@EnableConfigurationProperties
public static class TestProcessConfig {

    @Bean
    @ConfigurationProperties(prefix = "myApp")
    TestAppSettings appUnderTestSettings() {
        return new TestAppSettings();
    }

    @Bean
    @ConfigurationProperties(prefix = "myApp.debug")
    TestAppDebugSettings appUnderTestDebugSettings() {
        return new TestAppDebugSettings();
    }

    @Bean
    ServiceEndpoint appUnderTestEndpoint() {
        return new ServiceEndpoint(ServiceEndpoint.DEFAULT_SCHEME);
    }

    @Bean
    public LocalTestProcessCtl appUnderTestProcess(
        ServiceEndpoint      appUnderTestEndpoint,
        TestAppSettings      appUnderTestSettings,
        TestAppDebugSettings appUnderTestDebugSettings) {
        
        LocalAppProcessConfigTemplate template = LocalAppProcessConfigTemplate
                .builder()
                .appEndpoint(appUnderTestEndpoint)
                .testAppSettings(appUnderTestSettings)
                .testAppDebugSettings(appUnderTestDebugSettings)
                .build();

        return template.defaultTestProcessBuilder()
                .build();
    }
}
```
TestAppSettings and TestAppDebugSettings allow you to externalize the test process configuration, so you can enable or disable debugging, set the executable Jar location and other settings through the local environment.
The default wait strategy will be applied - polling an HTTP endpoint /health to determine when the process is healthy and test execution can begin.

## Configuring and starting a generic process

The GenericTestProcessLifecycle, allows you to take full control of how your test process will execute. You provide a startFunction and a stopFunction and the framework takes care of managing your process' lifecycle.
For example, with the below configuration, we can schedule the execution of several Java processes:
```
 @Bean
 GenericTestProcessLifecycle<List<Boolean>> processToSchedule() {
     return GenericTestProcessLifecycle.<List<Boolean>>builder()
             .startFunction(() ->
                 Flux.interval(Duration.of(1, SECONDS))
                     .take(2)
                     .map(none -> LocalTestProcessCtl.builder()
                         .command(() -> new CommandLine("java").addArgument("-jar").addArgument("test.jar"))
                         .waitingFor(new WaitStrategyBuilder().forLogMessagePattern("some-message").build())
                         .build())
                     .doOnNext(LocalTestProcessCtl::start)
                     .map(LocalTestProcessCtl::isRunning)
                     .collectList()
                     .block())
             .build();
}
```
## Wait Strategies
You configure wait strategies for your test process so that test execution proceeds only when your process is healthy. We have already demonstrated how a `WaitStrategy` is configured for a test process. Let's now take a deeper look at the wait strategies that the framework provides.

- ### Polling an HTTP endpoint
```
new WaitStrategyBuilder()
    .forHttp("http://lvh.me:8080/health")
    .build();
```
The HTTP wait strategy verifies that the configured endpoint is reachable and returns an HTTP 200 (OK) status code. The connect timeout is 1 second and the read timeout is 10 seconds.
- ### Scanning the test process' standard output for a message pattern
```
new WaitStrategyBuilder()
    .forLogMessagePattern(".*all systems up.*")
    .build();
```
This wait strategy scans your process' standard output line by line and tries to match the provided regular expression against each line.
- ### Composing wait strategies
```
new WaitStrategyBuilder()
    .forHttp("http://lvh.me:8080/health")
    .forHttp("http://lvh.me:8080/api/ready")
    .forLogMessagePattern(".*all systems up.*")
    .build();
```
You can compose multiple wait strategies. The composite wait strategy completes only when all of the provided wait strategies have completed. Note that wait strategies are not ordered in any way and the framework neither expects nor enforces this ordering.