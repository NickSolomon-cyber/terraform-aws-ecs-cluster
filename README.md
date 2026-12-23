### Usage

### Please paste below code
```

module "ecs-cluster" {
  source  = "NickSolomon-cyber/ecs-cluster/aws"
  name = "cluster name"
  version = "0.0.1"
  contaianerInsights = "enabled"

}
```


### Please run the following commands
```

terraform init

terraform apply -auto-approve
```