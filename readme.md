# Aplicando Testes de Software em .NET

Exercícios práticos sobre três tipos de testes em .NET, rodados no GitHub Codespaces com projetos de terceiros.

---

## 1. Testes Unitários com xUnit

**Repo:** https://github.com/renatogroffe/DotNet5-xUnit

O projeto implementa um conversor de temperatura. O teste `TestarConversaoTemperatura` verifica se o método `FahrenheitParaCelsius` retorna o valor correto para cinco entradas conhecidas:

```csharp
[Theory]
[InlineData(32, 0)]
[InlineData(47, 8.33)]
[InlineData(90.5, 32.5)]
[InlineData(120.18, 48.99)]
[InlineData(212, 100)]
public void TestarConversaoTemperatura(double fahrenheit, double celsius)
{
    double valorCalculado = ConversorTemperatura.FahrenheitParaCelsius(fahrenheit);
    Assert.Equal(celsius, valorCalculado);
}
```

O método testado aplica `(temperatura - 32) / 1.8` e arredonda para 2 casas decimais com `Math.Round`.

**Ajuste necessário:** os `.csproj` de `Temperatura` e `Temperatura.Testes` foram alterados de `net5.0` para `net9.0` para rodar no Codespace.

**Resultado:** todos os testes passaram.

🔗 Fork: https://github.com/gabrielsnascimento/DotNet5-xUnit

![Testes xUnit](assets/Captura%20de%20Tela%202026-05-22%20às%2011.40.54.png)

---

## 2. Testes com Mocks — Moq + FluentAssertions

**Repo:** https://github.com/renatogroffe/DotNet5-Moq-xUnit-FluentAssertions

O projeto simula uma análise de crédito. A classe `AnaliseCredito` consulta pendências de um CPF via `IServicoConsultaCredito`. Os testes usam um mock dessa interface para cobrir os quatro cenários de resposta:

```csharp
[Fact]
public void TestarCPFInvalidoMoq()
{
    // mock retorna null → ParametroEnvioInvalido
    var resultado = _analiseCredito.ConsultarSituacaoCPF("123A");
    resultado.Status.Should().Be(StatusConsultaCredito.ParametroEnvioInvalido);
}

[Fact]
public void TestarErroComunicacaoMoq()
{
    // mock lança exceção → ErroComunicacao
    var resultado = _analiseCredito.ConsultarSituacaoCPF("76217486300");
    resultado.Status.Should().Be(StatusConsultaCredito.ErroComunicacao);
}

[Fact]
public void TestarCPFSemPendenciasMoq()
{
    // mock retorna lista vazia → SemPendencias
    var resultado = _analiseCredito.ConsultarSituacaoCPF("60487583752");
    resultado.Status.Should().Be(StatusConsultaCredito.SemPendencias);
}

[Fact]
public void TestarCPFInadimplenteMoq()
{
    // mock retorna lista com uma pendência → Inadimplente
    var resultado = _analiseCredito.ConsultarSituacaoCPF("82226651209");
    resultado.Status.Should().Be(StatusConsultaCredito.Inadimplente);
}
```

**Ajuste necessário:** os `.csproj` de `ConsultaCredito` e `ConsultaCredito.Testes` foram alterados de `net5.0` para `net9.0`.

**Resultado:** todos os testes passaram.

🔗 Fork: https://github.com/gabrielsnascimento/DotNet5-Moq-xUnit-FluentAssertions

![Testes Moq](assets/Captura%20de%20Tela%202026-05-22%20às%2011.43.38.png)

---

## 3. Testes BDD com SpecFlow + xUnit

**Repo:** https://github.com/renatogroffe/ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos

O projeto é uma API REST que calcula juros compostos pelo endpoint `/CalculoFinanceiro/juroscompostos`. Os 7 cenários do arquivo `CalculoJurosCompostos.feature` testam diferentes combinações de valor, prazo e taxa:

```gherkin
Feature: Cálculo de Juros Compostos

  Scenario: Empréstimo de R$ 10.000 por 12 meses a 2% ao mês
    Dado que o valor do empréstimo é de R$ 10.000,00
    E que este empréstimo será por 12 meses
    E que a taxa de juros é de 2,00% ao mês
    Quando eu solicitar o cálculo do valor total a ser pago ao final do período
    Então o resultado será 12.682,42

  Scenario: Empréstimo de R$ 30.000 por 48 meses a 6% ao mês
    Dado que o valor do empréstimo é de R$ 30.000,00
    E que este empréstimo será por 48 meses
    E que a taxa de juros é de 6,00% ao mês
    Quando eu solicitar o cálculo do valor total a ser pago ao final do período
    Então o resultado será 378.337,41
```

A fórmula aplicada é `Valor Final = Valor Inicial × (1 + Taxa/100)^Meses`.

**Correções necessárias:** 5 dos 7 testes falhavam por imprecisão de `double` — o teste esperava `12682,42` mas o cálculo retornava `12682,417945625455`. O arquivo `CalculoJurosCompostosStepDefinition.cs` também tinha dois problemas: faltava o `using System;` e a variável estava com nome errado (`_resultado` em vez de `_valorCalculado`). Após corrigir os três pontos, a asserção ficou assim:

```csharp
using System;

[Then(@"o resultado será (.*)")]
public void EntaoOResultadoSera(double resultadoEsperado)
{
    Assert.Equal(
        Math.Round(resultadoEsperado, 2),
        Math.Round(_valorCalculado, 2)
    );
}
```

**Resultado:** após a correção, todos os 7 testes passaram.

🔗 Fork: https://github.com/gabrielsnascimento/ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos

![Testes SpecFlow](assets/Captura%20de%20Tela%202026-05-22%20às%2019.10.07.png)
