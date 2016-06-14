__ This is an on-going work from the Protocol Workgroup __

### Blockchain Protocol

#### Abstract
This document specifies the blockchain protocol for [Hyperledger](https://hyperledger.org) project. The specification outlines the architecture of the protocol and its functionality, including transport, encode, message structures, message flows, message processing instructions, message formats, and semantics.

#### Copyright Notice


#### Table of Contents

#### 1. Introduction

#### 1.1. Terminology

#### 1.2. Example of Transaction Flow

#### 2. Protocol Architecture
- Layer: TCP/HTTP2/GRPC/BCP  - Application
- Encoding: Protobuf

#### 2.1. Messaging Model
- Request/Response
- Streaming
- Broadcast

#### 2.2. State Machine
- Hello -> Transfer -> Operation -> Terminate

#### 2.3. Message Flows
- Normal
- Error

#### 3. Protocol Specification

#### 3.1. Overall Structure
- header, payload, extension (application or implementation specific area)

#### 3.2. Message Types
- Handshake
- Synch
- Transaction
- Consensus
- Status codes

#### 3.3. Requests and Responses
- For each message types, describe structure of request and response

#### 3.4. Encoding and Operation
- Establish connection
- Encode/decode message structures
- Example for each interaction

#### 4. Privacy for Entities

#### 5. Guidelines for Extending

#### 6. References