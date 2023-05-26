# CISCOPY Documentation

CISCOPY is a Python library for configuring and managing Cisco devices. It provides a set of classes and methods for generating configuration files, configuring interfaces, and managing routing tables.

## Installation

To install CISCOPY, run the following command:

```
pip install ciscopy

```

## Usage

### `Router` Class

The `Router` class represents a Cisco router. It provides methods for adding interfaces, configuring interfaces, and generating configuration files.

### `add_interface` Method

The `add_interface` method adds an interface to the router.

```
router = Router('router1')
router.add_interface('GigabitEthernet0/0', '192.168.1.1', '24')

```

### `configure_interface` Method

The `configure_interface` method configures an interface on the router.

```
router = Router('router1')
router.configure_interface('GigabitEthernet0/0', '192.168.1.1', '24')

```

### `generate_config` Method

The `generate_config` method generates a configuration file for the router.

```
router = Router('router1')
router.add_interface('GigabitEthernet0/0', '192.168.1.1', '24')
config = router.generate_config()

```

### `add_route` Method

The `add_route` method adds a route to the router.

```
router = Router('router1')
route = Route('192.168.2.0/24', '192.168.1.2', 1)
router.add_route(route)

```

### `generate_static_route_config` Method

The `generate_static_route_config` method generates configuration for all static routes on the router.

```
router = Router('router1')
route1 = StaticRoute('192.168.2.0/24', '192.168.1.2')
route2 = StaticRoute('192.168.3.0/24', '192.168.1.2')
router.add_route(route1)
router.add_route(route2)
config = router.generate_static_route_config()

```

The `configure_interface` method is used to configure the IP address and subnet mask of an interface on the router.

Here's an example of how to use the method:

```
router = Router("R1")
router.add_interface("GigabitEthernet0/0", "192.168.1.1", "24")
router.configure_interface("GigabitEthernet0/0", "192.168.1.100", "24")

```

This will add a new interface to the router with an IP address of `192.168.1.1` and a subnet mask of `255.255.255.0`. Then, the `configure_interface` method will be used to update the IP address of the interface to `192.168.1.100`.

Here's an example of how to use the `generate_config` method to generate the configuration for the router:

```
router = Router("R1")
router.add_interface("GigabitEthernet0/0", "192.168.1.1", "24")
router.add_interface("GigabitEthernet0/1", "192.168.2.1", "24")
print(router.generate_config())

```

This will add two new interfaces to the router and generate the configuration for the router. The output will be a string containing the configuration for the router.

Finally, here's an example of how to use the `generate_ospfv2_single_area` method to generate OSPFv2 single area configuration for the router:

```
router = Router("R1")
router.add_interface("GigabitEthernet0/0", "192.168.1.1", "24")
router.add_interface("GigabitEthernet0/1", "192.168.2.1", "24")
networks = ["192.168.1.0/24", "192.168.2.0/24"]
config = router.generate_ospfv2_single_area("0", router_id="1.1.1.1", networks=networks)
print(config)

```

This will add two new interfaces to the router and generate OSPFv2 single area configuration for the router with a router ID of `1.1.1.1` and the networks `192.168.1.0/24` and `192.168.2.0/24`. The output will be a list of strings containing the configuration for the router.

### `Interface` Class

The `Interface` class represents a Cisco interface. It provides methods for generating configuration for the interface and adding IP addresses.

### `generate_config` Method

The `generate_config` method generates a configuration for the interface.

```
interface = Interface('GigabitEthernet0/0', '192.168.1.1', '24')
config = interface.generate_config()

```

### `add_ip_address` Method

The `add_ip_address` method adds an IP address to the interface.

```
interface = Interface('GigabitEthernet0/0')
interface.add_ip_address('192.168.1.1', '24')

```

### `Route` Class

The `Route` class represents a routing table entry. It provides a method for generating configuration for the route.

### `generate_config` Method

The `generate_config` method generates a configuration for the route.

```
route = Route('192.168.2.0/24', '192.168.1.2', 1)
config = route.generate_config()

```

### Subclasses of `Route` Class

There are several subclasses of the `Route` class that represent different routing protocols:

- `RIPRoute`
- `EIGRPRoute`
- `OSPFRoute`
- `ConnectedRoute`
- `StaticRoute`

Each of these classes has a different default administrative distance and can be used to specify the routing protocol for a particular route.

## Conclusion

CISCOPY provides a convenient and easy-to-use interface for configuring and managing Cisco devices. It is a powerful tool for network administrators and engineers who need to manage large numbers of devices efficiently and effectively.

## Contribution

To contribute to CISCOPY, please fork the repository and submit a pull request.

## Attributes

### `Router` Class

### Properties

- `hostname` (str) - The hostname of the router.
- `interfaces` (list) - A list of `Interface` objects representing the interfaces on the router.
- `routes` (list) - A list of `Route` objects representing the routes in the router's routing table.

### Methods

- `add_interface(name: str, ip_address: str, subnet_mask: str) -> None` - Adds an interface to the router.
- `configure_interface(interface_name: str, ip_address: str, subnet_mask: str) -> None` - Configures an interface on the router.
- `generate_config() -> str` - Generates a configuration file for the router.
- `add_route(route: Route) -> None` - Adds a route to the router's routing table.
- `generate_static_route_config() -> str` - Generates configuration for all static routes on the router.

### `Interface` Class

### Properties

- `name` (str) - The name of the interface.
- `ip_address` (str) - The IP address of the interface.
- `subnet_mask` (str) - The subnet mask of the interface.

### Methods

- `add_ip_address(ip_address: str, subnet_mask: str) -> None` - Adds an IP address to the interface.
- `generate_config() -> str` - Generates a configuration for the interface.

### `Route` Class

### Properties

- `destination_network` (str) - The destination network for the route.
- `next_hop` (str) - The next hop for the route.
- `metric` (int) - The metric for the route.
- `admin_distance` (int) - The administrative distance for the route.

### Methods

- `generate_config() -> str` - Generates a configuration for the route.

### Subclasses

- `RIPRoute` - A subclass of `Route` for RIP routes.
- `EIGRPRoute` - A subclass of `Route` for EIGRP routes.
- `OSPFRoute` - A subclass of `Route` for OSPF routes.
- `ConnectedRoute` - A subclass of `Route` for connected routes.
- `StaticRoute` - A subclass of `Route` for static routes.

## Testing

CISCOPY includes a test suite with unit tests for the `Router`, `Interface`, and `Route` classes. To run the tests, use the following command:

Method | Required Parameters | Brief Description | Demo
-- | -- | -- | --
init | hostname (str) | Initializes a new Router object with the given hostname. | router = Router('R1')
connect | N/A | Connects to the router via SSH. | router.connect()
disconnect | N/A | Disconnects from the router. | router.disconnect()
add_interface | name (str), ip_address (str), subnet_mask (str) | Adds a new interface to the router. | router.add_interface('GigabitEthernet0/0', '10.0.0.1', '255.255.255.0')
configure_interface | interface_name (str), ip_address (str), subnet_mask (str) | Configures an existing interface on the router. | router.configure_interface('GigabitEthernet0/0', '10.0.0.1', '255.255.255.0')
generate_config | N/A | Generates a configuration file for the router. | router.generate_config()
generate_ospfv2_single_area | area_id (str), router_id (str), networks (list), passive_interface (str) | Generates OSPFv2 single-area configuration for the router. | router.generate_ospfv2_single_area('0.0.0.0', '1.1.1.1', ['10.0.0.0/24', '172.16.0.0/16'], 'GigabitEthernet0/0')
add_subinterface | interface_name (str), vlan_id (int), ip_address (str), subnet_mask (str) | Adds a new subinterface to the router. | router.add_subinterface('GigabitEthernet0/1', 10, '192.168.1.1', '255.255.255.0')
add_route | destination_network (str), next_hop (str), metric (int), admin_distance (int) | Adds a new route to the router's routing table. | router.add_route('192.168.0.0/24', '10.0.0.2', 1, 120)


