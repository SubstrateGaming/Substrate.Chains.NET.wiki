# VARA Blockchain: A Look Under the Hood

![vara logo](https://vara.network/images/seo/vara-network-og.jpg)

VARA Blockchain is a layer-1 blockchain built on top of the Gear Protocol. It's designed specifically for building and deploying decentralized applications (dApps). Here's a breakdown of its key features:

**Developer-Friendly Focus:**

* **Modular SDK Architecture:** VARA Network's SDK boasts a modular design, allowing developers to seamlessly integrate blockchain functionalities into their dApps.
* **Simple and Intuitive API:** The API is designed to be easy to understand and use, making it less intimidating for developers of all experience levels.

**Scalability and Performance:**

* **Leveraging Gear Protocol:** Built on Gear Protocol, VARA Blockchain inherits its ability to handle fast transactions and high scalability. This ensures dApps can handle increasing data loads without compromising performance.

**True Decentralization:**

* **Independent Smart Contract Execution:** VARA strives for true decentralization by enabling smart contracts to execute their functionalities without relying on external components.

**VARA Token (VARA):**

* **Transaction Fees:** VARA is used to pay transaction fees within the network.
* **Securing the Network:** VARA token holders can participate in the consensus mechanism, which helps secure the VARA Blockchain.
* **Potential dApp Developer Rewards (Model Dependent):** Depending on the specific dApp and its economic model, VARA tokens might be used to incentivize developers.

**Benefits for dApp Developers:**

* **Faster Development Cycles:** VARA's tools and infrastructure aim to expedite the dApp development process.
* **Scalability for Growth:** The blockchain can adapt to handle the growing needs of a dApp as its user base and data traffic increase.
* **Enhanced Security:** The decentralized architecture offers strong resistance to attacks and tampering.

**Exploring VARA Blockchain Further:**
* **Vara Network Website:** [ https://vara.network/](https://vara.network/)
* **Vara Token Economy:** [ https://wiki.vara.network/docs/tokenomics/](https://wiki.vara.network/docs/tokenomics/)

***

## How to Connect a .NET Library to VARA in Unity

**There is currently no official documentation or libraries for connecting .NET libraries to VARA in Unity.**
**However, there are a few workarounds you can try:**

1. **Using NuGet:** 

* The VARA RPC API supports NuGet which can be used to interact with the VARA network from Unity.
* You need to install **Vara.Core** package in **Manage NuGet Packages**. 
* You can use docs in NuGet official site: https://www.nuget.org/

2. **Using gRPC:**

* The VARA RPC API supports gRPC, which can be used to interact with the VARA network from Unity.
* You will need to generate gRPC client libraries for .NET from the VARA API protobuf description.
* **Protobuf description of the VARA API**: [ https://github.com/gear-foundation/vara-wiki](https://github.com/gear-foundation/vara-wiki)
* Once you have generated the gRPC client libraries, you can use them to send requests to the VARA RPC API and receive responses.

3. **Using the HTTP API:**

* The VARA RPC API is also available over HTTP.
* You can use the standard Unity HTTP libraries to send requests to the VARA RPC API and receive responses.

***

