## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| agent\_mode | Agent lifecycle mode. Stateless tears down the agent after every Azure DevOps job. | `string` | `"Stateless"` | no |
| automatic\_resource\_prediction | Optional automatic standby-agent prediction configuration. Leave null for no automatic prediction. | <pre>object({<br>    prediction_preference = optional(string, "Balanced")<br>  })</pre> | `null` | no |
| azure\_devops\_organizations | Azure DevOps organizations to connect to the pool. The parallelism total must equal maximum\_concurrency. | <pre>list(object({<br>    url         = string<br>    parallelism = number<br>    projects    = optional(list(string))<br>  }))</pre> | n/a | yes |
| azure\_devops\_permission | Optional pool administrator permission configuration. kind supports Inherit or SpecificAccounts. | <pre>object({<br>    kind = string<br>    administrator_account = optional(object({<br>      groups = optional(list(string), [])<br>      users  = optional(list(string), [])<br>    }))<br>  })</pre> | `null` | no |
| create\_dev\_center | Create a Dev Center. Set to false to use dev\_center\_id. | `bool` | `true` | no |
| create\_dev\_center\_project | Create a Dev Center Project. Set to false to use dev\_center\_project\_id. | `bool` | `true` | no |
| create\_network\_role\_assignments | Create Reader and Network Contributor role assignments on the VNet for the DevOpsInfrastructure service principal. | `bool` | `false` | no |
| custom\_dev\_center\_name | Override the generated Dev Center resource name. | `string` | `null` | no |
| custom\_dev\_center\_project\_name | Override the generated Dev Center Project resource name. | `string` | `null` | no |
| custom\_managed\_devops\_pool\_name | Override the generated Managed DevOps Pool resource name. | `string` | `null` | no |
| custom\_name | Override the base name produced by the standard labels module. | `string` | `null` | no |
| deployment\_mode | Specifies how the infrastructure is deployed. | `string` | `"terraform"` | no |
| dev\_center\_id | Existing Dev Center ID. Required when creating a project without creating a Dev Center. | `string` | `null` | no |
| dev\_center\_identity | Optional managed identity configuration for the Dev Center. | <pre>object({<br>    type         = string<br>    identity_ids = optional(list(string), [])<br>  })</pre> | `null` | no |
| dev\_center\_project\_description | Description assigned to the Dev Center Project. | `string` | `"Managed DevOps Pool project managed by Terraform."` | no |
| dev\_center\_project\_id | Existing Dev Center Project ID. Required when create\_dev\_center\_project is false. | `string` | `null` | no |
| dev\_center\_project\_identity | Optional managed identity configuration for the Dev Center Project. | <pre>object({<br>    type         = string<br>    identity_ids = optional(list(string), [])<br>  })</pre> | `null` | no |
| devops\_infrastructure\_principal\_id | Object ID of the Microsoft DevOpsInfrastructure enterprise application in the tenant. | `string` | `null` | no |
| enable | Set to false to prevent the module from creating resources. | `bool` | `true` | no |
| environment | Environment, for example prod, dev, staging or shared. | `string` | `""` | no |
| extra\_tags | Additional tags to merge with the standard tags. | `map(string)` | `null` | no |
| identity\_ids | User Assigned Managed Identity IDs assigned to the Managed DevOps Pool. | `list(string)` | `[]` | no |
| images | Agent images. Configure exactly one of id or well\_known\_image\_name for each image. | <pre>list(object({<br>    id                    = optional(string)<br>    well_known_image_name = optional(string)<br>    aliases               = optional(list(string), [])<br>    buffer                = optional(string, "*")<br>  }))</pre> | <pre>[<br>  {<br>    "buffer": "*",<br>    "well_known_image_name": "ubuntu-24.04/latest"<br>  }<br>]</pre> | no |
| label\_order | Order of labels used to construct names and tags. | `list(any)` | <pre>[<br>  "name",<br>  "environment",<br>  "location"<br>]</pre> | no |
| location | Azure region where the Dev Center, Project and Managed DevOps Pool are created. | `string` | n/a | yes |
| managedby | ManagedBy tag value. | `string` | `"terraform-az-modules"` | no |
| manual\_resource\_prediction | Optional manual standby-agent schedule. Leave null for cold-start-only scaling. | <pre>object({<br>    all_week_schedule = optional(number)<br>    time_zone_name    = optional(string, "UTC")<br>    monday_schedule = optional(list(object({<br>      count = number<br>      time  = string<br>    })), [])<br>    tuesday_schedule = optional(list(object({<br>      count = number<br>      time  = string<br>    })), [])<br>    wednesday_schedule = optional(list(object({<br>      count = number<br>      time  = string<br>    })), [])<br>    thursday_schedule = optional(list(object({<br>      count = number<br>      time  = string<br>    })), [])<br>    friday_schedule = optional(list(object({<br>      count = number<br>      time  = string<br>    })), [])<br>    saturday_schedule = optional(list(object({<br>      count = number<br>      time  = string<br>    })), [])<br>    sunday_schedule = optional(list(object({<br>      count = number<br>      time  = string<br>    })), [])<br>  })</pre> | `null` | no |
| maximum\_concurrency | Maximum number of agents that can be created concurrently. | `number` | `1` | no |
| maximum\_dev\_boxes\_per\_user | Optional maximum number of Dev Boxes each user can create across the project. | `number` | `null` | no |
| name | Name, for example app, platform or mxcore. | `string` | `""` | no |
| os\_disk\_storage\_account\_type | OS disk type. Supported values are Premium, Standard and StandardSSD. | `string` | `"Standard"` | no |
| project\_catalog\_item\_sync\_enabled | Whether project catalogs associated with the Dev Center can synchronize catalog items. | `bool` | `false` | no |
| repository | Terraform module repository URL used in resource tags. | `string` | `"https://github.com/terraform-az-modules/terraform-azurerm-managed-devops-pool"` | no |
| resource\_group\_name | Name of the standard resource group in which resources are created. Do not use an Azure-managed resource group protected by a deny assignment. | `string` | n/a | yes |
| resource\_position\_prefix | Controls the placement of the resource type keyword in generated resource names.<br><br>- If true, the keyword is prepended, for example: mdp-core-dev-centralus.<br>- If false, the keyword is appended, for example: core-dev-centralus-mdp. | `bool` | `true` | no |
| security | Optional agent security and Key Vault certificate configuration. | <pre>object({<br>    interactive_logon_enabled = optional(bool, false)<br>    key_vault_management = optional(object({<br>      key_vault_certificate_ids  = list(string)<br>      certificate_store_location = optional(string)<br>      certificate_store_name     = optional(string)<br>      key_export_enabled         = optional(bool, false)<br>    }))<br>  })</pre> | `null` | no |
| sku\_name | Azure VM SKU used by Managed DevOps Pool agents. | `string` | `"Standard_D2ads_v5"` | no |
| stateful\_grace\_period\_time\_span | How long an idle stateful agent waits for another job before shutdown. | `string` | `"00:00:00"` | no |
| stateful\_maximum\_agent\_lifetime | Maximum lifetime of a stateful agent before replacement. | `string` | `"7.00:00:00"` | no |
| storage | Optional attached data disk configuration for agents. | <pre>object({<br>    disk_size_in_gb      = number<br>    caching              = optional(string)<br>    drive_letter         = optional(string)<br>    storage_account_type = optional(string, "Standard_LRS")<br>  })</pre> | `null` | no |
| subnet\_id | Dedicated subnet delegated to Microsoft.DevOpsInfrastructure/pools. The subnet and pool must be in the same Azure region. | `string` | `null` | no |
| virtual\_network\_id | VNet resource ID used as the scope for optional network role assignments. | `string` | `null` | no |
| work\_folder | Optional custom work folder used by every agent. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| azure\_devops\_organization\_urls | Azure DevOps organization URLs associated with the pool. |
| dev\_center\_id | The created or supplied Dev Center ID. |
| dev\_center\_name | The name of the Dev Center created by the module. |
| dev\_center\_project\_id | The created or supplied Dev Center Project ID. |
| dev\_center\_project\_name | The name of the Dev Center Project created by the module. |
| managed\_devops\_pool\_id | The ID of the Managed DevOps Pool. |
| managed\_devops\_pool\_name | The name of the Managed DevOps Pool and Azure DevOps agent pool. |
| subnet\_id | The delegated subnet ID used by the pool agents. |
| tags | Tags applied to resources created by this module. |

