
provider "aws" {
  profile = "default"
  region = "us-east-2"
access_key = "AKIAS****"
secret_key = "lbKxeNx1c****"
}

resource "aws_s3_bucket" "portal-return-posting" {
  bucket = "portal-return-posting"
}

resource "aws_s3_bucket_acl" "bucket_acl" {
  bucket = aws_s3_bucket.portal-return-posting.id
  acl    = "private"
}

resource "aws_s3_bucket_lifecycle_configuration" "bucket-config" {
  bucket = aws_s3_bucket.portal-return-posting.bucket

  rule {
    id = "portal-return-posting"
    

    filter {
      and {
        prefix = "portal_return_posting/"

        tags = {
          rule      = "log"
          autoclean = "true"
        }
      }
    }

    status = "Enabled"


    transition {
      days          = 30
      storage_class = "GLACIER"
    }

    transition {
      days          = 120
      storage_class = "DEEP_ARCHIVE"
    }
  }
}
resource "aws_s3_bucket" "portal-refund-posting" {
  bucket = "portal-refund-posting"
}

resource "aws_s3_bucket_acl" "bucket_acl2" {
  bucket = aws_s3_bucket.portal-refund-posting.id
  acl    = "private"
}

resource "aws_s3_bucket_lifecycle_configuration" "bucket-config1" {
  bucket = aws_s3_bucket.portal-refund-posting.bucket

  rule {
    id = "portal-refund-posting"

    

    filter {
      and {
        prefix = "portal-refund-posting/"

        tags = {
          rule      = "log"
          autoclean = "true"
        }
      }
    }

    status = "Enabled"


    transition {
      days          = 30
      storage_class = "GLACIER"
    }

    transition {
      days          = 120
      storage_class = "DEEP_ARCHIVE"
    }
  }
}
resource "aws_s3_bucket" "portal-daily-activity" {
  bucket = "portal-daily-activity"
}

resource "aws_s3_bucket_acl" "bucket_acl3" {
  bucket = aws_s3_bucket.portal-daily-activity.id
  acl    = "private"
}

resource "aws_s3_bucket_lifecycle_configuration" "bucket-config3" {
  bucket = aws_s3_bucket.portal-daily-activity.bucket

  rule {
    id = "portal-daily-activity"

   

    filter {
      and {
        prefix = "portal-daily-activity/"

        tags = {
          rule      = "log"
          autoclean = "true"
        }
      }
    }

    status = "Enabled"


    transition {
      days          = 30
      storage_class = "GLACIER"
    }

    transition {
      days          = 120
      storage_class = "DEEP_ARCHIVE"
    }
  }
}
resource "aws_s3_bucket" "portal-amf-acknowledgement" {
  bucket = "portal-amf-acknowledgement"
}

resource "aws_s3_bucket_acl" "bucket_acl4" {
  bucket = aws_s3_bucket.portal-amf-acknowledgement.id
  acl    = "private"
}

resource "aws_s3_bucket_lifecycle_configuration" "bucket-config4" {
  bucket = aws_s3_bucket.portal-amf-acknowledgement.bucket

  rule {
    id = "portal-amf-acknowledgement"

   
    filter {
      and {
        prefix = "portal-amf-acknowledgement/"

        tags = {
          rule      = "log"
          autoclean = "true"
        }
      }
    }

    status = "Enabled"


    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }

    transition {
      days          = 120
      storage_class = "DEEP_ARCHIVE"
    }
  }
}
