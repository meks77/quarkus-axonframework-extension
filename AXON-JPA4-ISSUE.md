# How to reproduce JPA4 issue

## Pre-requisites

### check out the repository and switch to the prepared branch
```shell
git clone https://github.com/meks77/quarkus-axonframework-extension.git
cd quarkus-axonframework-extension
git checkout quarkus-4.0-upgrade-axon-jpa4
```

### build the code without tests

```shell
mvn clean install -DskipTests
```

### Docker
Docker must be installed, because the tests are starting database containers

## eventstore jpa exceptions

### Cause

`jakarta.persistence.EntityManagerFactory.createEntityManager()` was removed

### reproduce

```shell
mvn test -f eventstores/jpa-eventstore/pom.xml
```

thrown exceptions:
```
Caused by: java.lang.NoSuchMethodError: 'jakarta.persistence.EntityManager jakarta.persistence.EntityManagerFactory.createEntityManager()'
        at org.axonframework.messaging.core.unitofwork.transaction.jpa.JpaTransactionalExecutorProvider$1.apply(JpaTransactionalExecutorProvider.java:76)
        at org.axonframework.eventsourcing.eventstore.jpa.AggregateBasedJpaEventStorageEngine.queryToken(AggregateBasedJpaEventStorageEngine.java:568)
        at org.axonframework.eventsourcing.eventstore.jpa.AggregateBasedJpaEventStorageEngine.firstToken(AggregateBasedJpaEventStorageEngine.java:559)
        at org.axonframework.eventsourcing.eventstore.StorageEngineBackedEventStore.firstToken(StorageEngineBackedEventStore.java:131)
        at org.axonframework.eventsourcing.eventstore.InterceptingEventStore.firstToken(InterceptingEventStore.java:160)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.lambda$new$2(PooledStreamingEventProcessorConfiguration.java:110)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.lambda$initializeTokenStore$3(Coordinator.java:347)
        at java.base/java.util.concurrent.CompletableFuture.uniComposeStage(CompletableFuture.java:1187)
        at java.base/java.util.concurrent.CompletableFuture.thenCompose(CompletableFuture.java:2341)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.initializeTokenStore(Coordinator.java:341)
        at org.axonframework.common.ProcessUtils.executeUntilTrue(ProcessUtils.java:102)
        at org.axonframework.common.ProcessUtils.executeUntilTrue(ProcessUtils.java:91)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.start(Coordinator.java:164)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.lambda$start$1(PooledStreamingEventProcessor.java:195)
        at java.base/java.util.concurrent.CompletableFuture.uniComposeStage(CompletableFuture.java:1187)
        at java.base/java.util.concurrent.CompletableFuture.thenCompose(CompletableFuture.java:2341)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.start(PooledStreamingEventProcessor.java:195)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorModule.lambda$registerEventProcessor$11(PooledStreamingEventProcessorModule.java:159)
        at org.axonframework.common.configuration.AbstractComponent.lambda$initLifecycle$0(AbstractComponent.java:133)
        at org.axonframework.common.configuration.LifecycleRegistry.lambda$onStart$1(LifecycleRegistry.java:110)
        at org.axonframework.common.configuration.HierarchicalLifecycleRegistry.lambda$onStart$0(HierarchicalLifecycleRegistry.java:79)
        at org.axonframework.common.configuration.DefaultAxonApplication$AxonConfigurationImpl.lambda$invokeLifecycleHandlers$2(DefaultAxonApplication.java:223)
        at org.axonframework.common.FutureUtils.runFailing(FutureUtils.java:144)
        at org.axonframework.common.configuration.DefaultAxonApplication$AxonConfigurationImpl.lambda$invokeLifecycleHandlers$3(DefaultAxonApplication.java:223)
        at java.base/java.util.stream.ReferencePipeline$3$1.accept(ReferencePipeline.java:197)
        at java.base/java.util.Spliterators$ArraySpliterator.forEachRemaining(Spliterators.java:1024)
        at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:509)
        at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499)
        at java.base/java.util.stream.ReduceOps$ReduceOp.evaluateSequential(ReduceOps.java:921)
        at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:234)
        at java.base/java.util.stream.ReferencePipeline.reduce(ReferencePipeline.java:662)
        at org.axonframework.common.configuration.DefaultAxonApplication$AxonConfigurationImpl.invokeLifecycleHandlers(DefaultAxonApplication.java:225)
        ... 29 more
```

## tokenstore jpa exceptions

### Cause

`jakarta.p.find(java.lang.Clasersistence.EntityManagers, java.lang.Object, jakarta.persistence.LockModeType)` was removed

### reproduce

```shell
mvn test -f tokenstores/tokenstore-jpa/pom.xml
```

Result:
```
Caused by: java.lang.NoSuchMethodError: 'java.lang.Object jakarta.p.find(java.lang.Clasersistence.EntityManagers, java.lang.Object, jakarta.persistence.LockModeType)'
        at org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.JpaTokenStore.getConfig(JpaTokenStore.java:462)
        at org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.JpaTokenStore.lambda$retrieveStorageIdentifier$12(JpaTokenStore.java:451)
        at org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.JpaTokenStore.lambda$execute$13(JpaTokenStore.java:483)
        at org.axonframework.common.tx.MaterializingResource.apply(MaterializingResource.java:108)
        at org.axonframework.common.jpa.EntityManagerExecutor.apply(EntityManagerExecutor.java:68)
        at org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.JpaTokenStore.execute(JpaTokenStore.java:480)
        at org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.JpaTokenStore.retrieveStorageIdentifier(JpaTokenStore.java:449)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork.lambda$executeWithResult$0(UnitOfWork.java:167)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork.safe(UnitOfWork.java:185)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork.lambda$executeWithResult$1(UnitOfWork.java:167)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork$UnitOfWorkProcessingContext.lambda$safe$3(UnitOfWork.java:336)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork$UnitOfWorkProcessingContext.lambda$intercept$15(UnitOfWork.java:528)
        at org.axonframework.messaging.core.timeout.TimeoutUnitOfWorkFactory$TimeoutInterceptor.interceptPhase(TimeoutUnitOfWorkFactory.java:162)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork$UnitOfWorkProcessingContext.intercept(UnitOfWork.java:528)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork$UnitOfWorkProcessingContext.lambda$runNextPhase$11(UnitOfWork.java:497)
        at java.base/java.util.concurrent.CompletableFuture$UniCompose.tryFire(CompletableFuture.java:1150)
        at java.base/java.util.concurrent.CompletableFuture$Completion.run(CompletableFuture.java:482)
        at org.axonframework.common.DirectExecutor.execute(DirectExecutor.java:54)
        at java.base/java.util.concurrent.CompletableFuture.uniComposeStage(CompletableFuture.java:1184)
        at java.base/java.util.concurrent.CompletableFuture.thenComposeAsync(CompletableFuture.java:2352)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork$UnitOfWorkProcessingContext.lambda$runNextPhase$13(UnitOfWork.java:496)
        at java.base/java.util.stream.ReferencePipeline$3$1.accept(ReferencePipeline.java:197)
        at java.base/java.util.concurrent.ConcurrentLinkedQueue.forEachFrom(ConcurrentLinkedQueue.java:1037)
        at java.base/java.util.concurrent.ConcurrentLinkedQueue$CLQSpliterator.forEachRemaining(ConcurrentLinkedQueue.java:894)
        at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:509)
        at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499)
        at java.base/java.util.stream.ReduceOps$ReduceOp.evaluateSequential(ReduceOps.java:921)
        at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:234)
        at java.base/java.util.stream.ReferencePipeline.reduce(ReferencePipeline.java:662)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork$UnitOfWorkProcessingContext.runNextPhase(UnitOfWork.java:509)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork$UnitOfWorkProcessingContext.executeAllPhaseHandlers(UnitOfWork.java:438)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork$UnitOfWorkProcessingContext.commit(UnitOfWork.java:421)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork.execute(UnitOfWork.java:147)
        at org.axonframework.messaging.core.unitofwork.UnitOfWork.executeWithResult(UnitOfWork.java:168)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.start(PooledStreamingEventProcessor.java:193)
        at org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorModule.lambda$registerEventProcessor$11(PooledStreamingEventProcessorModule.java:159)
        at org.axonframework.common.configuration.AbstractComponent.lambda$initLifecycle$0(AbstractComponent.java:133)
        at org.axonframework.common.configuration.LifecycleRegistry.lambda$onStart$1(LifecycleRegistry.java:110)
        at org.axonframework.common.configuration.HierarchicalLifecycleRegistry.lambda$onStart$0(HierarchicalLifecycleRegistry.java:79)
        at org.axonframework.common.configuration.DefaultAxonApplication$AxonConfigurationImpl.lambda$invokeLifecycleHandlers$2(DefaultAxonApplication.java:223)
        at org.axonframework.common.FutureUtils.runFailing(FutureUtils.java:144)
        at org.axonframework.common.configuration.DefaultAxonApplication$AxonConfigurationImpl.lambda$invokeLifecycleHandlers$3(DefaultAxonApplication.java:223)
        at java.base/java.util.stream.ReferencePipeline$3$1.accept(ReferencePipeline.java:197)
        at java.base/java.util.Spliterators$ArraySpliterator.forEachRemaining(Spliterators.java:1024)
        at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:509)
        at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499)
        at java.base/java.util.stream.ReduceOps$ReduceOp.evaluateSequential(ReduceOps.java:921)
        at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:234)
        at java.base/java.util.stream.ReferencePipeline.reduce(ReferencePipeline.java:662)
        at org.axonframework.common.configuration.DefaultAxonApplication$AxonConfigurationImpl.invokeLifecycleHandlers(DefaultAxonApplication.java:225)
        ... 29 more

```

## How to update axon dependency

In the root pom you'll find the following dependency:

```xml
<dependency>
    <groupId>org.axonframework</groupId>
    <artifactId>axon-framework-bom</artifactId>
    <version>5.4.2</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>
```

Simply replace to your preferred version.