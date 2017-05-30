기본적인 내용을 찾아서 소스 코드로 만들어 주신 황희님께 감사드립니다.
https://gist.github.com/happyjem/2d6fcf2edd5c9d4b1eb8f08e1b5bf1a4


최종 완성 메서드

        private DateTime UnixTimeStampToDateTimeForNew(long unixTimeStamp)
        {
            var dateTimeOffset = DateTimeOffset.FromUnixTimeSeconds(unixTimeStamp);
            var dateTime = dateTimeOffset.DateTime.ToLocalTime();
            return dateTime;
        }