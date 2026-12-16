{
  "version": 4,
  "terraform_version": "1.17.3",
  "serial": 15,
  "lineage": "d4b8a01b-c66d-52fc-b16c-47516c127fa2",
  "outputs": {
    "vpc_cidr": {
      "value": "10.32.0.0/16",
      "type": "string"
    },
    "vpc_id": {
      "value": "vpc-0fd9e55256af221f6",
      "type": "string"
    }
  },
  "resources": [
    {
      "mode": "managed",
      "type": "aws_vpc",
      "name": "balerica-vpc",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "schema_version": 1,
          "attributes": {
            "arn": "arn:aws:ec2:us-east-1:144916746075:vpc/vpc-0fd9e55256af221f6",
            "assign_generated_ipv6_cidr_block": false,
            "cidr_block": "10.32.0.0/16",
            "default_network_acl_id": "acl-0622561ab0943296b",
            "default_route_table_id": "rtb-0f49938dc94d0d7ef",
            "default_security_group_id": "sg-001ff0bdc70d5f7a3",
            "dhcp_options_id": "dopt-0c670b068ec2c541b",
            "enable_dns_hostnames": false,
            "enable_dns_support": true,
            "enable_network_address_usage_metrics": false,
            "id": "vpc-0fd9e55256af221f6",
            "instance_tenancy": "default",
            "ipv4_ipam_pool_id": null,
            "ipv4_netmask_length": null,
            "ipv6_association_id": "",
            "ipv6_cidr_block": "",
            "ipv6_cidr_block_network_border_group": "",
            "ipv6_ipam_pool_id": "",
            "ipv6_netmask_length": 0,
            "main_route_table_id": "rtb-0f49938dc94d0d7ef",
            "network_firewall_association": [],
            "owner_id": "144916746075",
            "region": "us-east-1",
            "tags": {
              "Name": "Balerica-vpc",
              "Owner": "Chewbacca",
              "Planet": "Mustafar",
              "Service": "application1"
            },
            "tags_all": {
              "Name": "Balerica-vpc",
              "Owner": "Chewbacca",
              "Planet": "Mustafar",
              "Service": "application1"
            }
          },
          "sensitive_attributes": [],
          "identity_schema_version": 0,
          "identity": {
            "account_id": "144916746075",
            "id": "vpc-0fd9e55256af221f6",
            "region": "us-east-1"
          },
          "private": "eyJzY2hlbWFfdmVyc2lvbiI6IjEifQ=="
        }
      ]
    }
  ],
  "check_results": null
}