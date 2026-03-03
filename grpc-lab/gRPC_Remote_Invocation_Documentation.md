# 📡 gRPC Remote Invocation -- Technical Documentation

## 1. Overview

This document describes the configuration, deployment, and remote
invocation of a Java-based gRPC service within the lab network.

The goal was to validate remote connectivity from **infra-core01** to a
gRPC server running on **192.168.1.210:50051**.

------------------------------------------------------------------------

## 2. Network Architecture

**Network:** 192.168.1.0/24

  Host                 IP              Role
  -------------------- --------------- -----------------------
  infra-core01         Client          gRPC Client (grpcurl)
  grpc-srv01 / prd05   192.168.1.210   Java gRPC Server

Service Port:

    50051 (HTTP/2 - plaintext)

------------------------------------------------------------------------

## 3. gRPC Service Definition

File: `greeter.proto`

``` proto
syntax = "proto3";

option java_multiple_files = true;
option java_package = "cl.farmijo.lab.grpc";
option java_outer_classname = "GreeterProto";

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

### Important Note

The `.proto` file does NOT declare a `package` statement.

This means the exposed service name is:

    Greeter

NOT:

    cl.farmijo.lab.grpc.Greeter

The `java_package` option only affects generated Java code, not the
runtime gRPC service name.

------------------------------------------------------------------------

## 4. Server Execution

The Java gRPC server runs with:

    mvn clean package
    mvn exec:java

Listening on:

    0.0.0.0:50051

Verification on server:

    ss -ltnp | grep 50051

Expected output example:

    LISTEN 0      4096      0.0.0.0:50051      ... java

------------------------------------------------------------------------

## 5. Client Installation (infra-core01)

grpcurl installed via binary download from:

https://github.com/fullstorydev/grpcurl/releases

Verification:

    grpcurl --version

------------------------------------------------------------------------

## 6. Service Discovery

From infra-core01:

    grpcurl -plaintext       -proto greeter.proto       192.168.1.210:50051       list

Expected output:

    Greeter

------------------------------------------------------------------------

## 7. Remote Method Invocation

Command executed from infra-core01:

    grpcurl -plaintext       -proto greeter.proto       -d '{"name":"Franco"}'       192.168.1.210:50051       Greeter/SayHello

Expected response:

``` json
{
  "message": "Hola Franco (via gRPC)!"
}
```

------------------------------------------------------------------------

## 8. Validation Summary

The following were successfully validated:

-   TCP connectivity to port 50051
-   HTTP/2 communication
-   Protobuf serialization/deserialization
-   Service exposure
-   Remote invocation across VMs
-   Correct method resolution without package prefix

------------------------------------------------------------------------

## 9. Lessons Learned

1.  `java_package` does not define the runtime gRPC namespace.
2.  The service name depends strictly on the `package` declaration in
    the proto file.
3.  If no package is declared, the service is exposed by its simple
    name.
4.  grpcurl can validate service exposure even without server reflection
    when using `-proto`.

------------------------------------------------------------------------

## 10. Next Technical Steps (Planned)

-   Enable gRPC reflection
-   Add interceptors for logging
-   Instrument latency metrics
-   Send structured logs to Splunk
-   Perform concurrent load testing
-   Convert service to systemd unit

------------------------------------------------------------------------

**Author:** Franco Armijo\
**Environment:** Debian Lab -- 192.168.1.0/24\
**Protocol:** gRPC over HTTP/2 (plaintext)
